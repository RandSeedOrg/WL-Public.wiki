# WL deployment document

## Code repository

* https://github.com/WL-fun/WL-Private.git

## Environment description

| Environment name | Purpose | Domain name | Git branch | ic environment switching command |
| --- | --- | --- | --- | --- |
| Development | For R&D joint debugging and technical verification | https://dev.worldlottery.fun | develop | npm run ic-env:dev |
| Testing | For testing and UI acceptance | https://test.worldlottery.fun | test | npm run ic-env:test |
| Production | Provide services to customers | https://worldlottery.fun <br/> https://www.worldlottery.fun | main | npm run ic-env:prod |

## Pre-environment preparation
* **ic command line tool installation:**   
Refer to the official website tutorial [https://internetcomputer.org/docs/current/developer-docs/getting-started/install/](https://internetcomputer.org/docs/current/developer-docs/getting-started/install/)

* **NodeJS environment installation:**   
Refer to the official website tutorial [https://nodejs.org/zh-cn/download/package-manager](https://nodejs.org/zh-cn/download/package-manager)

* **Install ic-mops**
```bash
npm i -g ic-mops
```


## Deployment process

### 1. Code pull
```bash
git clone https://github.com/WL-fun/WL-Private.git
```
### 2. Environment switch
* **Local** environment  

```bash
# start local ic environment
dfx start --background
# Install npm dependencies
npm install
# Switch ic release environment to development environment
npm run ic-env:local
```


* **Development** environment  

```bash
# Switch to develop branch
git checkout develop
# Pull the latest remote code
git pull -r
# Install npm dependencies
npm install
# Switch ic release environment to development environment
npm run ic-env:dev
```

* **Test** environment

```bash
# Switch to test branch
git checkout test
# Pull the latest remote code
git pull -r
# Install npm dependencies
npm install
# Switch ic release environment to test environment
npm run ic-env:test
```

* **Production** environment

```bash
# Switch to main branch
git checkout main
# Pull the latest remote code
git pull -r
# Install npm dependencies
npm install
# Switch ic release environment to production environment
npm run ic-env:prod
```

### 3. Compile and deploy

* **Deploy pay_center**

```bash
./deploy-pay.sh
```

* **Deploy play_record**

```bash
./deploy-record.sh
```

* **Deploy ProjectL_backend**  

```bash 
./deploy-backend.sh 
``` 

* **Deploy ProjectL_frontend** 

```bash 
./deploy-frontend.sh
```

* **Deploy all backend canisters**  

```bash 
./deploy-services.sh
```

* **Deploy all canisters**  

```bash 
./deploy-all.sh
```


