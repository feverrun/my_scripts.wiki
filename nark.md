`/root/nark/Config/Config.json`
`/root/nark/Config/Nark.lic`
`/root/nark/logfile/`


`docker run --name nark -p 58001:80 -dit -v /root/nark/Config:/app/Config -v /root/nark/logfile:/app/logfile --privileged=true --restart always nolanhzy/nark:latest
`
