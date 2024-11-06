# WL deployment document

## Code repository

* https://github.com/WL-fun/WL-Private.git

## Environment description

| Environment name | Purpose | Domain name | Git branch | ic environment switching command |
| --- | --- | --- | --- | --- |
| Development | For R&D joint debugging and technical verification | https://dev.worldlottery.fun | develop | npm run ic-env:dev |
| Testing | For testing and UI acceptance | https://test.worldlottery.fun | test | npm run ic-env:test |
| Production | Provide services to customers | https://worldlottery.fun | main | npm run ic-env:prod |

## Pre-environment preparation
* **ic command line tool installation:** Refer to the official website tutorial [https://internetcomputer.org/docs/current/developer-docs/getting-started/install/](https://internetcomputer.org/docs/current/developer-docs/getting-started/install/)
* **nodejs environment installation:** Refer to the official website tutorial [https://nodejs.org/zh-cn/download/package-manager](https://nodejs.org/zh-cn/download/package-manager)

## Deployment process

### 1. Code pull
```bash
git clone https://github.com/WL-fun/WL-Private.git
```
### 2. Environment switch
* Development environment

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

* Test environment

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

* Production environment

```bash
# Switch to main branch
git checkout main
# Pull the latest remote code
git pull -r
# Install npm dependencies
npm install
# Switch ic release environment to production environment
npm run ic-env:main
```

### 3. Compile and deploy

* **deploy pay_center**

```bash
dfx deploy pay_center --network ic
```

* **deploy play_record**

```bash
dfx deploy play_record --network ic
```

* **deploy ProjectL_backend**  

```bash 
dfx deploy ProjectL_backend --network ic 
``` 

* **deploy ProjectL_frontend** 

```bash 
dfx generate pay_center 
dfx generate play_record 
dfx generate ProjectL_backend 
dfx build ProjectL_frontend --network ic 
dfx canister install ProjectL_frontend --network ic -m upgrade
```

