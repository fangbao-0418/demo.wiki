# 简介
pm2 是一个带有负载均衡功能的Node应用的进程管理器

# 解决的问题
node进程 ctrl+c结束不掉进程 需通过 lsof -i :[端口号]等方式

# 安装
npm install pm2 -g

# 使用
```
pm2 start app.js
pm2 start npm -- start      # 开启 npm start '--' 后边传递参数
pm2 restart [App name|id]   # 重启进程
pm2 list                    # 列出所有进程
pm2 show [App name|id]
pm2 stop [App name|id]
pm2 delete all              # kill and delete all apps
pmd delete [APP name|id]    # kill app with App name|id
```
