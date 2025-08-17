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

### 1. Code pull & environment 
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
# Switch to some version branch
git checkout vx.x.x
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

#### 3.1 Admin Platform  

* Admin（Core control for WLMC）

```bash
./deploy-admin.sh
```

* Admin App（Frontend for WLMC）

```bash
./deploy-admin-app.sh
```

#### 3.2 User and Account Related Modules  

* User Center

```bash
./deploy-user.sh
```

* Account Center（formerly Payment Center, now running in parallel, will be replaced later）

```bash
./deploy-account.sh
```

* Payment Center

```bash
./deploy-pay.sh
```

#### 3.3 Product and Game Related Modules

* Product Management

```bash 
./deploy-product-manager.sh 
```

* Lucky Nickel  

```bash 
./deploy-instant-win.sh 
``` 

* Quick Quid  

```bash 
./deploy-instant-win.sh 
``` 

#### 3.4 Community Governance and Asset Management

* Assets DAO  

```bash 
./deploy-assets-management.sh 
``` 

* Staking  

```bash 
./deploy-staking.sh 
``` 

#### 3.5 User Frontend

```bash 
./deploy-frontend.sh 
```