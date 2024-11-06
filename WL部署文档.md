## 代码仓库

*	https://github.com/WL-fun/WL-Private.git

## 环境说明


| 环境名 | 用途 | 域名 | Git分支 | ic环境切换命令 |
| --- | --- | --- | --- | --- |
| 开发 | 用于研发联调和技术验证 | https://dev.worldlottery.fun | develop | npm run ic-env:dev |
| 测试 | 用于测试和UI验收 | https://test.worldlottery.fun | test | npm run ic-env:test |
| 生产 | 为客户提供服务 | https://worldlottery.fun | main | npm run ic-env:prod |

## 前置环境准备
* **ic命令行工具安装：** 参考官网教程[https://internetcomputer.org/docs/current/developer-docs/getting-started/install/](https://internetcomputer.org/docs/current/developer-docs/getting-started/install/)
* **nodejs环境安装：** 参考官网教程[https://nodejs.org/zh-cn/download/package-manager](https://nodejs.org/zh-cn/download/package-manager)

## 部署流程

### 1. 代码拉取
```bash
git clone https://github.com/WL-fun/WL-Private.git
```
### 2. 环境准备
* 开发环境 

```bash
# 切到 develop 分支
git checkout develop
# 拉取最新远端代码
git pull -r
# 安装npm依赖
npm install
# 将ic发布环境切换为开发环境
npm run ic-env:dev
```

* 测试环境

```bash
# 切到 test 分支
git checkout test
# 拉取最新远端代码
git pull -r
# 安装npm依赖
npm install
# 将ic发布环境切换为测试环境
npm run ic-env:test
```

* 生产环境

```bash
# 切到 main 分支
git checkout main
# 拉取最新远端代码
git pull -r
# 安装npm依赖
npm install
# 将ic发布环境切换为生产环境
npm run ic-env:main
```

### 3. 编译发布

* **发布 pay_center** 

```bash
dfx deploy pay_center --network ic
```

* **发布 play_record** 

```bash
dfx deploy play_record --network ic
```

* **发布 ProjectL_backend** 

```bash
dfx deploy ProjectL_backend --network ic
```

* **发布 ProjectL_frontend** 

```bash
dfx generate pay_center
dfx generate play_record
dfx generate ProjectL_backend
dfx build ProjectL_frontend --network ic
dfx canister install ProjectL_frontend --network ic -m upgrade
```