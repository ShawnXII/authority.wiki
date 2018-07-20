Welcome to the authority wiki!
vue 权限组件 <authority-management></authority-management>

每个页面使用该组件去统一管理权限
功能:
 1.推送权限(push-permissions) 自动获取<authority-management> 节点下面的 带有@click事件的元素 或者带permissions标签的元素推送至后端
 2.控制权限(check-permissions) 控制带@click事件 或者带permissions标签的元素 [通过设置元素disabled=true]