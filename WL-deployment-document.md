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

* **Install WebAssembly-supported CLang compilation environment** Different computers may vary and you might encounter some issues. Please resolve them yourself and record the solutions here after resolution.

* **Install ic-mops**
```bash
npm i -g ic-mops
```

## Local Development

### 1. Pull code and initialize environment
```bash
git clone https://github.com/WL-fun/WL-Private.git

cd WL-Private && npm install
```

### 2. Initialize nns-local user and switch to nns-local user

```bash
chmod +x ./nns-local-init.sh && ./nns-local-init.sh

dfx identity use nns-local
```

### 3. Local runtime

```bash
# Start local runtime environment
npm run deploy:local

# Start local frontend
npm run start
# Start local admin frontend
npm run admin:start
```

### 4. Admin configuration

* Step 1:
Open the admin configuration page [http://localhost:5173/](http://localhost:5173/), click the `Login` button, log in using II, then check the principal id in the upper right corner.

* Step 2: Add admin canister control permissions to the currently logged-in user
```
dfx canister update-settings --add-controller <principal id from upper right corner> admin
```

* Step 3: Refresh the admin page

* Step 4: After refreshing, you can see the System menu, and you can grant yourself more user permissions through the graphical interface

> Feel free to add more steps


## Deployment process

### 1. Environment switch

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

### 2. Compile and deploy  

#### 1. Admin Platform  

* Admin（Core control for WLMC）

```bash
./deploy-admin.sh
```

* Admin App（Frontend for WLMC）

```bash
./deploy-admin-app.sh
```

#### 2. User and Account Related Modules  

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

#### 3. Product and Game Related Modules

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

#### 4. Community Governance and Asset Management

* Assets DAO  

```bash 
./deploy-assets-management.sh 
``` 

* Staking  

```bash 
./deploy-staking.sh 
``` 

#### 5. User Frontend

```bash 
./deploy-user.sh
```