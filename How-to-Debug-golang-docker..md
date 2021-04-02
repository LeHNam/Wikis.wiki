1-In Dockerfile - add cmd 

```RUN go get github.com/githubnemo/CompileDaemon && go get github.com/go-delve/delve/cmd/dlv```

```ENTRYPOINT CompileDaemon -build="go build -gcflags=\"all=-N-l\" -o build/store ./main/aa/main.go" -command="dlv --listen=:2348 --headless=true --api-version=2 --accept-multiclient exec ./build/store"```


2-In docker-compose.yml - add cmd

```      - 2348:2348```
    ```security_opt:```
      ```- "apparmor=unconfined"```
    ```cap_add:```
      ```- SYS_PTRACE```

![image](https://user-images.githubusercontent.com/38838516/113408320-5816af00-93d9-11eb-90ad-4f2ee47dabcd.png)
4- Run docker-compose up and click debug button
3- Setup in goland
![image](https://user-images.githubusercontent.com/38838516/113408365-7086c980-93d9-11eb-9a5c-cffd723f0744.png)

