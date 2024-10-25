## nark已废弃

`/root/nark/Config/Config.json`
`/root/nark/Config/Nark.lic`
`/root/nark/logfile/`


```
docker run --name nark -p 58001:80 -dit \
-v /root/nark/Config:/app/Config \
-v /root/nark/logfile:/app/logfile \
--privileged=true \
--restart always \
nolanhzy/nark:latest
```


## pro
```
sudo docker run -dit \
--name pro -p 58001:5016 \
-v /root/proData:/app/Data \
-e Prolic=第2步获取的Proid \
-e User=自定义管理帐号 \
-e Pwd=自定义管理密码(八位以上包含大小写字母、数字或特殊字符) \
-e ServerProxy=这里填写反代地址 \
--restart=always \
--privileged=true \
nolanhzy/pro:latest
```
