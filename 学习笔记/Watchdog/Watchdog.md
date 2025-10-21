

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

