

# Watchdog

[TOC]

> 基于 RK3568 芯片学习相关知识

## 基础知识

[RK3568 芯片手册 Watchdog](./RK3568_Watchdog.pdf)

Watchdog 通过 APB 接口与外部总线通信，用寄存器块存储配置和计数信息，靠中断与复位控制模块完成超时触发中断或复位的核心逻辑。

## SylixOS 驱动初始化

### 驱动入口

```
dwWdtInit → API_WatchdogDrvInstall → API_PlatformDriverRegister
```

### 驱动安装 API_WatchdogDrvInstall

安装 watchdog 驱动框架到系统内核，通过`API_WatchdogDrvInstall()` 向操作系统内核注册标准化的设备操作函数集**，**对应 `file_operations` 结构体：

```c
INT  API_WatchdogDrvInstall (VOID)
{
...
    struct file_operations  fileop;
    fileop.fo_open  = __watchdogOpen;
    fileop.fo_close = __watchdogClose;
    fileop.fo_ioctl = __watchdogIoctl;

    _G_iWatchDogDrvNum = API_IosDrvInstallEx2(&fileop, LW_DRV_TYPE_NEW_1);
...
    return  (ERROR_NONE);
}
```

#### API_IosDrvInstallEx2

查找全局系统驱动表`_S_deventryTbl`，并为其分配一个空闲条目`pdeventry`，将新驱动操作接口`file_operations`绑定至该条目：

```c
INT  API_IosDrvInstallEx2 (struct file_operations  *pfileop, INT  iType)
{
...                                                        
    for (iDrvNum = 1; iDrvNum < LW_CFG_MAX_DRIVERS; iDrvNum++) {        /*  搜索驱动程序表              */
        if (_S_deventryTbl[iDrvNum].DEVENTRY_bInUse == LW_FALSE) {
            pdeventry = &_S_deventryTbl[iDrvNum];                       /*  找到空闲位置                */
            break;
        }
    }
...    
    pdeventry->DEVENTRY_bInUse     = LW_TRUE;                           /*  填写驱动程序表              */
...
    pdeventry->DEVENTRY_pfuncDevOpen    = pfileop->fo_open;
    pdeventry->DEVENTRY_pfuncDevClose   = pfileop->fo_close;
    pdeventry->DEVENTRY_pfuncDevIoctl   = pfileop->fo_ioctl;
...
    
    return  (iDrvNum);
}
```
#### __watchdogOpen

通过 `LW_DEV_INC_USE_COUNT` 管理设备的使用计数，只支持独占访问，然后通过`API_IosFdNodeAdd` 创建文件描述符节点`pfdnode`，与看门狗设备`pwdtdev`相关联，并返回创建的`pfdnode`，为后续通过文件描述符操作设备提供参数：

```c
static LONG  __watchdogOpen (PLW_DEV_HDR  pdevhdr, PCHAR  pcName, INT  iFlags, INT  iMode)
{

    PLW_WATCHDOG_DEVICE     pwdtdev = (PLW_WATCHDOG_DEVICE)pdevhdr;
...
    API_SemaphoreMPend(pwdtdev->WATCHDOG_hDevLock, LW_OPTION_WAIT_INFINITE);
    if (LW_DEV_INC_USE_COUNT(&pwdtdev->WATCHDOG_devHdr) > 1) {
        _ErrorHandle(EBUSY);
        goto    __dev_dev_use_count;
    }

    pfdnode = API_IosFdNodeAdd(&pwdtdev->WATCHDOG_fdNode, (dev_t)pwdtdev, 0, iFlags, iMode,
                               0, 0, 0, LW_NULL, &bIsNew);


    if ((iFlags & (O_PEEKONLY | O_DIRECTORY)) == 0) {                   /*  非 PEEKONLY 打开            */
        if (__watchdogStart(pwdtdev) != ERROR_NONE) {                   /*  打开设备后, 立即启动看门狗  */
            goto    __fd_node_dev;
        }
    }
    API_SemaphoreMPost(pwdtdev->WATCHDOG_hDevLock);
...
    return  ((LONG)pfdnode);
}
```

#### __watchdogIoctl

通过处理预定义命令，实现看门狗状态查询、参数配置、喂狗等关键操作:

```c
static INT  __watchdogIoctl (PLW_FD_ENTRY  pfdentry, INT  iCmd, LONG  lArg)
{
    PLW_WATCHDOG_DEVICE   pwdtdev;
...
    pwdtdev = (PLW_WATCHDOG_DEVICE)pfdentry->FDENTRY_pdevhdrHdr;

    API_SemaphoreMPend(pwdtdev->WATCHDOG_hDevLock, LW_OPTION_WAIT_INFINITE);

    switch (iCmd) {

    case WDIOC_GETSUPPORT:
        if (!lArg) {
            _ErrorHandle(EINVAL);
            iRet = PX_ERROR;
            break;
        }
        lib_memcpy((PVOID)lArg, &pwdtdev->WATCHDOG_info, sizeof(pwdtdev->WATCHDOG_info));
        break;

    case WDIOC_GETBOOTSTATUS:
        if (!lArg) {
            _ErrorHandle(EINVAL);
            iRet = PX_ERROR;
            break;
        }
        *(UINT *)lArg = pwdtdev->WATCHDOG_uiBootStatus;
        break;

    case WDIOC_GETSTATUS:
        iRet = __watchdogGetStatus(pwdtdev, (UINT *)lArg);
        break;

    case WDIOC_SETOPTIONS:
        if (!lArg) {
            _ErrorHandle(EINVAL);
            iRet = PX_ERROR;
            break;
        }

        uiOpt = *(UINT *)lArg;
        if ((uiOpt & WDIOS_DISABLECARD) && (uiOpt & WDIOS_ENABLECARD)) {
            _ErrorHandle(EINVAL);
            iRet = PX_ERROR;
            break;
        }

        if (uiOpt & WDIOS_DISABLECARD) {
            iRet = __watchdogStop(pwdtdev);
        }

        if (uiOpt & WDIOS_ENABLECARD) {
            iRet = __watchdogStart(pwdtdev);
        }

        break;

    case FIOFSTATGET:
        if (!lArg) {
            _ErrorHandle(EINVAL);
            iRet = PX_ERROR;
            break;
        }
        pstat             = (struct stat *)lArg;
        pstat->st_dev     = LW_DEV_MAKE_STDEV(&pwdtdev->WATCHDOG_devHdr);
        pstat->st_ino     = (ino_t)0;                                   /*  相当于唯一节点              */
        pstat->st_mode    = 0666 | S_IFCHR;                             /*  默认属性                    */
        pstat->st_nlink   = 1;
        pstat->st_uid     = 0;
        pstat->st_gid     = 0;
        pstat->st_rdev    = 1;
        pstat->st_size    = 0;
        pstat->st_blksize = 0;
        pstat->st_blocks  = 0;
        pstat->st_atime   = API_RootFsTime(LW_NULL);                    /*  默认使用 root fs 基准时间   */
        pstat->st_mtime   = API_RootFsTime(LW_NULL);
        pstat->st_ctime   = API_RootFsTime(LW_NULL);
        break;

    case WDIOC_SETTIMEOUT:
        iRet = __watchdogSetTimeout(pwdtdev, (INT *)lArg);
        break;

    case WDIOC_GETTIMEOUT:
        iRet = __watchdogGetTimeout(pwdtdev, (INT *)lArg);
        break;

    case WDIOC_KEEPALIVE:
        iRet = __watchdogPing(pwdtdev);
        break;

    case WDIOC_GETTIMELEFT:
        iRet = __watchdogGetTimeLeft(pwdtdev, (INT *)lArg);
        break;

    default:
        _ErrorHandle(ENOSYS);
        iRet = PX_ERROR;
        break;
    }
    API_SemaphoreMPost(pwdtdev->WATCHDOG_hDevLock);

    return  (iRet);
}
```

#### __watchdogClose

通过`API_IosFdNodeDec` 删除文件描述符节点`pfdnode`，并调用 `LW_DEV_DEC_USE_COUNT` 减少设备的使用计数：

```c
static INT  __watchdogClose (PLW_FD_ENTRY  pfdentry)
{
    PLW_WATCHDOG_DEVICE  pwdtdev;
    PLW_FD_NODE          pfdnode;
    
    pwdtdev = (PLW_WATCHDOG_DEVICE)pfdentry->FDENTRY_pdevhdrHdr;
    pfdnode = (PLW_FD_NODE)pfdentry->FDENTRY_pfdnode;

    API_SemaphoreMPend(pwdtdev->WATCHDOG_hDevLock, LW_OPTION_WAIT_INFINITE);

    if (LW_DEV_GET_USE_COUNT(&pwdtdev->WATCHDOG_devHdr) > 0) {          /*  避免 close 函数并发问题     */
        API_IosFdNodeDec(&pwdtdev->WATCHDOG_fdNode, pfdnode, LW_NULL);  /*  删除一个设备文件节点        */
        LW_DEV_DEC_USE_COUNT(&pwdtdev->WATCHDOG_devHdr);
    }

    API_SemaphoreMPost(pwdtdev->WATCHDOG_hDevLock);

    return  (ERROR_NONE);
}
```

### 设备注册 API_PlatformDriverRegister(&_G_dwWdtInstance)

注册具体的 watchdog 硬件驱动实例，SylixOS 下将其归为平台类总线设备驱动：

```c
INT  API_PlatformDriverRegister (PLW_DRV_INSTANCE  pdrvinstance)
{
...
    pdrvinstance->DRVHD_pbustype = &_G_bustypePlatform;
    return  (API_DriverRegister(pdrvinstance));
}
```

平台总线全局变量定义：<a name="平台总线定义"></a>

```c
static LW_BUS_TYPE  _G_bustypePlatform = {
    .BUS_pcName     = "platform",
    .BUS_pfuncMatch = __platformMatch,
    .BUS_pfuncProbe = __platformProbe,
    .BUS_uiFlag     = BUS_AUTO_PROBE | BUS_FORCE_DRV_PROBE,
};
```

然后调用`API_DriverRegister -> __busAddDriver` 向总线添加驱动

#### __busAddDriver

`_List_Line_Add_Ahead` 将驱动添加到总线驱动链表中，并通过`__drvAttach`匹配设备和驱动

```c
static INT  __busAddDriver (PLW_DRV_INSTANCE  pdrvinstance)
{
    PLW_DEV_INSTANCE  pdevinstance;
    PLW_LIST_LINE     plineNode;
    PLW_BUS_TYPE      pbustype = pdrvinstance->DRVHD_pbustype;
...
    __BUS_DRV_LIST_LOCK(pbustype);
    _List_Line_Add_Ahead(&pdrvinstance->DRVHD_lineBus,
                         &pbustype->BUS_plineDrvList);                  /*  将驱动添加到总线驱动链表中  */
    __BUS_DRV_LIST_UNLOCK(pbustype);

    if (pbustype->BUS_uiFlag & BUS_AUTO_PROBE) {                        /*  设置了总线自动 probe        */

        __BUS_DEV_LIST_LOCK(pbustype);
        for (plineNode  = pbustype->BUS_plineDevList;
             plineNode != LW_NULL;
             plineNode  = _list_line_get_next(plineNode)) {             /*  遍历总线上的设备            */

            pdevinstance = _LIST_ENTRY(plineNode, LW_DEV_INSTANCE, DEVHD_lineBus);
            
            __DEV_HD_LOCK(pdevinstance);
            iRet = __drvMatchDev(pdevinstance, pdrvinstance);           /*  检查设备和驱动是否匹配      */
            if (!iRet) {
                __drvAttach(pdevinstance, pdrvinstance);                /*  设备和驱动匹配上则进行关联  */
            }
            __DEV_HD_UNLOCK(pdevinstance);
        }
        __BUS_DEV_LIST_UNLOCK(pbustype);
    }

    return  (ERROR_NONE);
}
```

> 疑问：代码中 for 循环遍历总线上设备，设备是什么时候添加的呢？

> 参考[设备树解析章节](#设备树解析)

在`__busAddDriver`函数中遍历总线设备后，会先调用`__drvMatchDev`检查设备和驱动是否匹配，即调用平台总线的匹配函数`__platformMatch -> API_DeviceTreeDrvMatchDev`：

```c
__deviceTreeNodeMatch(pdevInstance->DEVHD_pdtnDev, pdrvInstance->DRVHD_pMatchTable)
```

其中第一个参数表示该设备的设备树节点，第二个参数表示驱动的驱动匹配表，即在看门狗驱动中传参下来的驱动结构体：

```c
static LW_DEVTREE_TABLE  _G_dwWdtMatch[] = {
    {
        .DTITEM_cCompatible = "snps,dw-wdt",
    },
    LW_DEVTREE_TABLE_END
};
static LW_DRV_INSTANCE  _G_dwWdtInstance = {
    .DRVHD_pcName         = "dw_wdt",
    .DRVHD_pMatchTable    = _G_dwWdtMatch,
    .DRVHD_pfuncProbe     = __dwWdtProbe,
};
```

检查到设备树节点和驱动匹配表相匹配后，调用`__drvAttach`接口将设备和驱动相关联，并调用驱动probe函数`DRVHD_pfuncProbe`：

```
static INT __drvAttach (PLW_DEV_INSTANCE  pdevinstance, PLW_DRV_INSTANCE  pdrvinstance)
{
    UINT    uiFlag;
    INT     iRet;

    /*
     *  绑定设备和驱动
     */
    __DRV_DEV_LIST_LOCK(pdrvinstance);
    _List_Line_Add_Ahead(&pdevinstance->DEVHD_lineDrv, &pdrvinstance->DRVHD_plineDevList);
    __DRV_DEV_LIST_UNLOCK(pdrvinstance);
    pdevinstance->DEVHD_pdrvinstance = pdrvinstance;

    if (pdevinstance->DEVHD_pdtnDev) {                                  /*  有设备树节点才处理          */
        iRet = API_PinBind(pdevinstance);                               /*  进行设备引脚的绑定处理      */
        if (iRet) {
            goto  __error_handle;
        }
    }

    uiFlag = pdevinstance->DEVHD_pbustype->BUS_uiFlag;
    if (pdevinstance->DEVHD_pbustype->BUS_pfuncProbe) {                 /*  总线的 probe 函数存在则调用 */
        iRet = pdevinstance->DEVHD_pbustype->BUS_pfuncProbe(pdevinstance);
    } else {
        uiFlag |= BUS_FORCE_DRV_PROBE;
    }

    if ((uiFlag & BUS_FORCE_DRV_PROBE) && (pdrvinstance->DRVHD_pfuncProbe)) {
        iRet = pdrvinstance->DRVHD_pfuncProbe(pdevinstance);            /*  驱动 probe 函数存在则调用   */
    }
...
    
    return  (ERROR_NONE);
...
}
```

#### __dwWdtProbe

初始化看门狗设备结构体`pdwwdt`，设置设备名`WATCHDOG_pcName`和设备操作函数集`WATCHDOG_ops`，并通过`API_DeviceTreeAddressIoremap`接口获取设备树中寄存器基址`reg = <0x0 0xfe600000 0x0 0x100>;`，后续配置时间并初始化设备相关信息，完成后调用`API_WatchdogTimeoutInit`接口初始化看门狗超时时间，并`__dwWdtSetTimeout`默认设置超时时间为5秒，随后调用`reset_control_deassert`解除复位状态，然后调用`API_WatchdogDevCreate`创建看门狗设备：

```c
static INT  __dwWdtProbe (PLW_DEV_INSTANCE  pdev)
{
    PLW_WATCHDOG_DEVICE  pwdtdev     = LW_NULL;
    __PDW_WDT            pdwwdt      = LW_NULL;
    PLW_DEVTREE_NODE     pdtnDev     = pdev->DEVHD_pdtnDev;
    ULONG                ulErrorCode = 0;

    pdwwdt = sys_zalloc(sizeof(__DW_WDT));


    device_initialize(&pdwwdt->dev);
    pdwwdt->dev.of_node = (struct device_node *)pdtnDev;

    pwdtdev = &pdwwdt->wdtdev;

    pwdtdev->WATCHDOG_pcName = "/dev/watchdog";
    pwdtdev->WATCHDOG_ops    = &_G_wdtops;

    pdwwdt->ulBaseAddr = (ULONG)API_DeviceTreeAddressIoremap(pdtnDev, 0);


    /*
     * 尝试请求看门狗专用定时器时钟源. 如果启用异步模式, 则必须提供该参数.
     * 否则退回到普通定时器/总线时钟配置, 其中第一个找到的时钟同时提供定时器和APB信号.
     */
    pdwwdt->pClk = devm_clk_get(&pdwwdt->dev, "tclk");

    if (clk_prepare_enable(pdwwdt->pClk)) {
        ulErrorCode = EINVAL;
        _DebugFormat(__ERRORMESSAGE_LEVEL, "enable %s failed.\r\n", "tclk");

        goto  __baseaddr_ioremap;
    }

    pdwwdt->ulRate = clk_get_rate(pdwwdt->pClk);
    if (pdwwdt->ulRate == 0) {
        ulErrorCode = EINVAL;
        _DebugFormat(__ERRORMESSAGE_LEVEL, "get %s rate failed.\r\n", "tclk");

        goto  __tclk_enable;
    }

    pdwwdt->pPclk = devm_clk_get_optional(&pdwwdt->dev, "pclk");
    if (IS_ERR(pdwwdt->pPclk)) {
        ulErrorCode = PTR_ERR(pdwwdt->pPclk);
        _DebugFormat(__ERRORMESSAGE_LEVEL, "get %s failed.\r\n", "pclk");

        goto  __tclk_enable;
    }

    if (clk_prepare_enable(pdwwdt->pPclk)) {
        ulErrorCode = errno;
        _DebugFormat(__ERRORMESSAGE_LEVEL, "enable %s failed.\r\n", "pclk");

        goto  __tclk_enable;
    }

    if (__dwWdtInitTimeouts(pdwwdt)) {
        goto  __pclk_enable;
    }

    pwdtdev->WATCHDOG_uiMaxTimeout = __dwWdtGetMaxTimeout(pdwwdt);
    pwdtdev->WATCHDOG_uiMinTimeout = __dwWdtGetMinTimeout(pdwwdt);

    pwdtdev->WATCHDOG_info.options          = WDIOF_KEEPALIVEPING | WDIOF_SETTIMEOUT;
    pwdtdev->WATCHDOG_info.firmware_version = 1;
    lib_strncpy((PCHAR)(pwdtdev->WATCHDOG_info.identity),
                "watchdog_dw",
                sizeof(pwdtdev->WATCHDOG_info.identity) - 1);

    if (API_WatchdogTimeoutInit(pwdtdev, 5, LW_NULL) != ERROR_NONE) {
        goto  __pclk_enable;
    }

    __dwWdtSetTimeout(pdwwdt, pwdtdev->WATCHDOG_uiTimeout);

    pdwwdt->pRst = devm_reset_control_get_optional_shared(&pdwwdt->dev, LW_NULL);

    reset_control_deassert(pdwwdt->pRst);

    if (API_WatchdogDevCreate(pwdtdev) != ERROR_NONE) {
        ulErrorCode = errno;
        goto  __pclk_enable;
    }

    return  (ERROR_NONE);
...
}
```

> 疑问：在 probe 函数中为什么需要设置默认超时时间呢？

> 保证看门狗芯片处于可控状态，默认状态下硬件超时值随机，若不设置，可能出现用户刚打开设备，但未设置超时时间，此时看门狗设备已经重启

`API_WatchdogDevCreate`函数主要是通过`iosDevAddEx`接口向内核系统添加看门狗设备：

```c
INT  API_WatchdogDevCreate (PLW_WATCHDOG_DEVICE  pwdtdev)
{
...
    if (iosDevAddEx(&pwdtdev->WATCHDOG_devHdr,
                    pwdtdev->WATCHDOG_pcName,
                    _G_iWatchDogDrvNum,
                    DT_CHR) != ERROR_NONE) {
...
    }

    return  (ERROR_NONE);
}
```

```c
ULONG  API_IosDevAddEx (PLW_DEV_HDR    pdevhdrHdr,
                        CPCHAR         pcDevName,
                        INT            iDrvNum,
                        UCHAR          ucType)
{
 ...   
    pdevhdrHdr->DEVHDR_usDrvNum = (UINT16)iDrvNum;
    pdevhdrHdr->DEVHDR_ucType   = ucType;                               /*  设备 d_type                 */
    pdevhdrHdr->DEVHDR_atomicOpenNum.counter = 0;                       /*  没有被打开过                */
    pdevhdrHdr->DEVHDR_ulDWatchs = 0ul;
    lib_strcpy(pdevhdrHdr->DEVHDR_pcName, pcName);                      /*  拷贝名字                    */
    
    _IosLock();                                                         /*  进入 IO 临界区              */
    
    usDevNum = __LW_DEV_NUMINIT(iDrvNum);
__again:                                                                /*  分配子设备号                */
    for (plineTemp  = _S_plineDevHdrHeader;
         plineTemp != LW_NULL;
         plineTemp  = _list_line_get_next(plineTemp)) {
        
        pdevhdrTemp = _LIST_ENTRY(plineTemp, LW_DEV_HDR, DEVHDR_lineManage);
        if (pdevhdrTemp->DEVHDR_usDrvNum == (UINT16)iDrvNum) {
            if (usDevNum == pdevhdrTemp->DEVHDR_usDevNum) {
                usDevNum++;
                goto    __again;
            }
        }
    }
    
    pdevhdrHdr->DEVHDR_usDevNum = usDevNum;
    __LW_DEV_NUMINIT(iDrvNum)   = usDevNum + 1;                         /*  添加入设备头链表            */
    _List_Line_Add_Ahead(&pdevhdrHdr->DEVHDR_lineManage, &_S_plineDevHdrHeader);

    
    return  (ERROR_NONE);
}
```

在初始化完成设备成员后，并分配未使用过的子设备号，然后添加设备到全局设备链表中`_S_plineDevHdrHeader`；

#### _G_wdtops

看门狗设备操作函数集，区别于驱动安装时的`file_operations`，是操作系统提供的标准设备接口，用于上层应用与驱动间交互，此操作函数集`LW_WATCHDOG_OPS`是驱动内部的硬件操作接口，封装了对看门狗硬件的具体控制逻辑：

```c
static LW_WATCHDOG_OPS  _G_wdtops = {                                   /* 驱动函数                     */
    .WATCHDOGOPS_pfuncStart        = __dwWdtStart,
    .WATCHDOGOPS_pfuncStop         = __dwWdtStop,
    .WATCHDOGOPS_pfuncSetTimeout   = __dwWdtSetTimeout,
    .WATCHDOGOPS_pfuncGetTimeLeft  = __dwWdtGetTimeleft,
    .WATCHDOGOPS_pfuncPing         = __dwWdtPing,
};
```

##### RK3568 看门狗超时时间计算

```c
#define DW_WDT_FIX_TOP(_idx)                    (1U << (16 + _idx))
static const UINT32     _G_uiDwWdtFixTops[DW_WDT_NUM_TOPS] = {
    DW_WDT_FIX_TOP(0),  DW_WDT_FIX_TOP(1),  DW_WDT_FIX_TOP(2),  DW_WDT_FIX_TOP(3),
    DW_WDT_FIX_TOP(4),  DW_WDT_FIX_TOP(5),  DW_WDT_FIX_TOP(6),  DW_WDT_FIX_TOP(7),
    DW_WDT_FIX_TOP(8),  DW_WDT_FIX_TOP(9),  DW_WDT_FIX_TOP(10), DW_WDT_FIX_TOP(11),
    DW_WDT_FIX_TOP(12), DW_WDT_FIX_TOP(13), DW_WDT_FIX_TOP(14), DW_WDT_FIX_TOP(15)
};
```

```c
static VOID  __dwWdtHandleTops (__PDW_WDT  pdwwdt, const UINT32 *puiTops)
{
    __DW_WDT_TIMEOUT  stTout;
    __PDW_WDT_TIMEOUT pstDst;
    INT               iVal;
    INT               iTidx;
    UINT64            uiMsec;

    /*
     * 遍历传递的 TOPs 数组并以秒和毫秒为单位计算相应的超时. 需要毫秒粒度来区分具有非常接近超时的TOPs,
     * 并进一步设置看门狗最大心跳设置.
     */
    for (iVal = 0; iVal < DW_WDT_NUM_TOPS; ++iVal) {
        stTout.uiTopVal = iVal;
        stTout.uiSec    = puiTops[iVal] / pdwwdt->ulRate;
        uiMsec          = (UINT64)puiTops[iVal] * MSEC_PER_SEC;
        do_div(uiMsec, pdwwdt->ulRate);
        stTout.uiMsec   = uiMsec - ((UINT64)stTout.uiSec * MSEC_PER_SEC);

        /*
         * 在超时数组中为当前TOP找到一个合适的位置, 以便该列表保持升序.
         */
        for (iTidx = 0; iTidx < iVal; ++iTidx) {
            pstDst = &pdwwdt->timeouts[iTidx];
            if ((stTout.uiSec > pstDst->uiSec) ||
                ((stTout.uiSec == pstDst->uiSec) && (stTout.uiMsec >= pstDst->uiMsec))) {
                continue;
            } else {
                swap(*pstDst, stTout);
            }
        }
        pdwwdt->timeouts[iVal] = stTout;
    }
}
```

先通过`__dwWdtHandleTops`计算生成超时时间数组，用于后续匹配：

```c
static UINT32  __dwWdtFindBestTop (__PDW_WDT  pdwwdt, UINT32  uiTimeout, UINT32 *puiTopVal)
{
    INT  i;

    /*
     * 查找超时大于或等于请求数的TOP. 注意, 如果无法达到请求的超时, 则选择具有最大超时的TOP.
     */
    for (i = 0; i < DW_WDT_NUM_TOPS; i++) {
        if (pdwwdt->timeouts[i].uiSec >= uiTimeout) {
            break;
        }
    }

    if (i == DW_WDT_NUM_TOPS) {
        i--;
    }

    *puiTopVal = pdwwdt->timeouts[i].uiTopVal;

    return  (pdwwdt->timeouts[i].uiSec);
}
```

完成后将匹配值写入对应寄存器中：

```c
writel(uiTopVal | uiTopVal << WDOG_TIMEOUT_RANGE_TOPINIT_SHIFT, pdwwdt->ulBaseAddr + DW_REG_WDT_TORR);
```

注意这里写入寄存器的并非计算后的时间，而是`_G_uiDwWdtFixTops`数组中成员，即预定义了16个超时时间档位，查看手册中对应的寄存器描述：

| Bit  | Attr | Reset Value | Description                                                  |
| ---- | ---- | ----------- | ------------------------------------------------------------ |
| 3:0  | RW   | 0x0         | timeout_period  This field is used to select the timeout period from which the  watchdog counter restarts. A change of the timeout period takes  effect only after the next counter restart (kick).   <br />The range of values available for a 32-bit watchdog counter are:  <br />4'b0000: 0x0000ffff  <br />4'b0001: 0x0001ffff   <br />4'b0010: 0x0003ffff   <br />4'b0011: 0x0007ffff   <br />4'b0100: 0x000fffff   <br />4'b0101: 0x001fffff   <br />4'b0110: 0x003fffff   <br />4'b0111: 0x007fffff   <br />4'b1000: 0x00ffffff   <br />4'b1001: 0x01ffffff   <br />4'b1010: 0x03ffffff   <br />4'b1011: 0x07ffffff   <br />4'b1100: 0x0fffffff   <br />4'b1101: 0x1fffffff   <br />4'b1110: 0x3fffffff   <br />4'b1111: 0x7fffffff |

看门狗的超时时间计算方式为：`TOP 值 / 时钟频率(Hz)`，基于预定义的 16 个档位，根据输入的超时时间中选择不小于请求值的最小 TOP 值，RK3568 看门狗使用时钟源频率为 24MHZ，因此最大超时时间为：`0x80000000 / 24MHz = 89`秒。

### 设备树解析

系统启动过程 `halBootThread`函数调用`API_PlatformBusInit`初始化平台总线，并通过`API_DeviceTreeDefaultPopulate`解析设备树节点：

```
static PVOID  halBootThread (PVOID  pvBootArg)
{
...
#if LW_CFG_DEVTREE_EN > 0
    API_PlatformBusInit();
    API_DeviceTreeDefaultPopulate();
#endif                                                                  /*  LW_CFG_DEVTREE_EN > 0       */
...
    return  (LW_NULL);
}
```

#### API_PlatformBusInit

`_G_bustypePlatform` 初始化，对应于设备注册时的[平台总线全局变量](#平台总线定义)

```c
INT  API_PlatformBusInit (VOID)
{
    return  (API_BusInit(&_G_bustypePlatform));
}
```

#### API_DeviceTreeDefaultPopulate

`API_DeviceTreeDefaultPopulate -> API_DeviceTreeDevPopulate -> __deviceTreeDevPopulate -> __deviceTreeDevCreate`

通过解析设备树文件，遍历各个节点创建对应平台设备，完成设备树外设节点的加载初始化；

后续`__deviceTreeDevCreate`函数内调用 `API_PlatformDeviceRegister` 接口，绑定设备挂载总线为`_G_bustypePlatform`：

```
INT  API_PlatformDeviceRegister (PLW_DEV_INSTANCE  pdevinstance)
{
...
    pdevinstance->DEVHD_pbustype = &_G_bustypePlatform;
    
    return  (API_DeviceRegister(pdevinstance));
}
```

通过 `API_DeviceRegister`函数调用`__busAddDevice`接口向总线添加设备

```
static INT  __busAddDevice (PLW_DEV_INSTANCE  pdevinstance)
{
    PLW_DRV_INSTANCE  pdrvinstance;
    PLW_LIST_LINE     plineNode;
    PLW_BUS_TYPE      pbustype = pdevinstance->DEVHD_pbustype;
    INT               iRet;

    __BUS_DEV_LIST_LOCK(pbustype);
    _List_Line_Add_Ahead(&pdevinstance->DEVHD_lineBus,
                         &pbustype->BUS_plineDevList);                  /*  添加设备到总线链表          */
    __BUS_DEV_LIST_UNLOCK(pbustype);
...
    return  (ERROR_NONE);
}
```

至此完成了向平台总线添加设备的操作，解释了设备注册时 for 循环总线列表上设备由来。

### 总结

因此整个流程按顺序应该是设备树解析（ 系统识别设备树，记录基础信息，在平台总线添加设备）->  驱动安装（在驱动表中添加看门狗驱动）-> 设备创建（初始化硬件，硬件具备工作能力）。

## 看门狗测试

```c
#include "SylixOS.h"
#include <stdio.h>
#include <stdlib.h>
#include <sys/watchdog.h>

#define  DEVICE_NAME        "/dev/watchdog"

#define wdt_iotcl(fd, cmd, arg) \
    if (ioctl(fd, cmd, arg)) { \
        printf("err cmd: %0x, err: %d\n", cmd, errno); \
        return -1; \
    }

int main (int argc, char **argv)
{
    int  iFd;
    int  iCount          = 0;
    int  iTimeOutVal     = 0;
    int  iSetTimeOutVal  = 5;
    int  iResidueTimeVal = 0;
    int  iOptions        = 0;

    if (argc > 1) {
        iSetTimeOutVal = lib_atoi(argv[1]);
    }

    iFd = open(DEVICE_NAME, O_RDWR);
    if (iFd < 0) {
        printf("failed to open device \n");
        return -1;
    }
                                                                        /*  先禁用看门狗                */
    iOptions = WDIOS_DISABLECARD;
    wdt_iotcl(iFd, WDIOC_SETOPTIONS, &iOptions);
                                                                        /*  获取设备超时时间            */
    wdt_iotcl(iFd, WDIOC_GETTIMEOUT, &iTimeOutVal);
    printf("default timeout val %d \n", iTimeOutVal);

    if (iTimeOutVal != iSetTimeOutVal) {
                                                                        /*  设置超时时间                */
        wdt_iotcl(iFd, WDIOC_SETTIMEOUT, &iSetTimeOutVal);              /*  返回一个相近的值            */

        wdt_iotcl(iFd, WDIOC_GETTIMEOUT, &iTimeOutVal);
        if (iTimeOutVal == iSetTimeOutVal) {
            printf("set timeout val is %d \n", iTimeOutVal);
        }
    }
                                                                        /*  使能看门狗                  */
    iOptions = WDIOS_ENABLECARD;
    wdt_iotcl(iFd, WDIOC_SETOPTIONS, &iOptions);

    iCount = iSetTimeOutVal + 1;
    while (iCount--) {
        sleep(1);
        wdt_iotcl(iFd, WDIOC_KEEPALIVE, NULL);                          /*  喂狗操作                    */
        wdt_iotcl(iFd, WDIOC_GETTIMELEFT, &iResidueTimeVal);
        printf("feed dog cnt %d, residue time: %d.\n",
               (iSetTimeOutVal - iCount), iResidueTimeVal);
    }

    printf("stop feed dog, wait system to restart... \n");

    iCount = iSetTimeOutVal + 1;
    while(iCount--) {
        wdt_iotcl(iFd, WDIOC_GETTIMELEFT, &iResidueTimeVal);             /*  获取剩余时间                */
        printf("residue time %d \n", iResidueTimeVal);
        sleep(1);
    }

    return  (0);
}

```

