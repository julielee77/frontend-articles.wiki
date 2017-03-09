# linux
## 常用命令
### excuate .py in mac
```
// git 
git add ./a.py
//或使用export
//export PATH=$PATH:XXXX
    
// proxy
chmod 777 ./a.py
// run
./a.py
```
### export PATH
```
export PATH=/users/xxx/bin:$PATH // 若在根目录将写入.bashrc
echo $PATH
```

### source
```
source  ~/.bashrc
```
### file操作
```
rename originName newName
cp sourceFile destFile
mv sourceFile destPath
```
options
```
-r 递归
-f forece
-n  
```
### wget
wget url
### ln
```
// -s | soft link
ln -s http.conf confighttp
rm -rf confighttp
```
### ssh
### grep
```
grep -rn "hello, world!"*

* -- all, including file name
-r -- recursion
-n -- show line number
```
## homebrew
1. install homebrew
2. install formula 
```
brew search node
brew install node@6
```
3. keychain invalid
![](images/homebrew_1.jpg)
## npm 镜像

```
npm config set registry https://registry.npm.taobao.org
// 或安装cnpm-- npm install -g cnpm --registry=https://registry.npm.taobao.org
/. 验证是否成功
npm config get registry
```
### nohup
```
nohup bin/grafana-server > /dev/null 2>&1  > start.out&
//jobs
//fg %n
```

```
ps -ef | grep /command/
kill -9 PID
```
### netstat
```
// 根据　端口查找PID和任务名
netstat -anp|grep 8088
```