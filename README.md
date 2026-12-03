fork自 micmtop/istoreos-for-edgepi-e87n

内核增加了NFQUEUE，Netfilter，BPF,TF功能，方便安装一些软件。其他未动，纯小白，用AI搞了2周，至少能用了。

重新编译后ABI变了，但内核安装显示的还是原来abi，不影响使用。想完美只能手动处理：改world里面旧abi，然后用/tools/install-kmods重新安装APK处理。



其他功能见原作者吧。
