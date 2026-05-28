# 55-宠物爱心救助领养系统-宠物救助领养系统

[文档地址](http://wechat.zjrcsy.cn/)

**技术栈：** Spring Boot + Vue

**访问说明：** 前后端分离部署；前端默认通过 Vite 开发服务或构建产物访问，后端提供 `/api` 接口与 `/upload` 图片资源访问。当前项目本地后端端口为 `8051`，前端开发服务端口为 `5173`，具体以 `src/main/resources/application.yml` 与 `frontend/vite.config.js` 配置为准。



## 补充说明

- 后端技术要点：Spring Boot 3、Spring Security + JWT、MyBatis-Plus、MySQL、统一响应结构、RBAC 角色权限、操作日志、本地图片上传与静态资源映射、Springdoc 接口文档等。
- 前端技术要点：Vue 3、Vue Router、Pinia、Axios、Element Plus、ECharts、Vite 等。


## 用户端

1. **首页：** 展示平台导航、公益救助轮播图、平台公告与核心业务入口，突出线索上报、领养流转和回访闭环。
2. **账户：** 支持普通用户、志愿者登录与注册；登录后通过 JWT 鉴权访问个人功能；不同角色展示不同入口。
3. **领养大厅：** 展示可领养宠物卡片；支持按宠物类型、性别等条件筛选；查看宠物照片、健康状态、救助站与领养信息。
4. **救助线索：** 用户可提交流浪宠物线索，填写宠物类型、发现地点、发现时间、紧急程度、描述、图片、联系人与电话；可查看自己提交的线索状态。
5. **领养申请：** 用户可查看自己的领养申请审核进度；申请通过后可查看电子领养协议，完成协议签署与详情查看。
6. **回访反馈：** 领养用户可查看回访任务，提交宠物健康、适应情况、饲养情况、反馈描述与图片，实现领养后的持续跟踪。
7. **志愿者工作台：** 志愿者可查看可接工单、我的工单、经手宠物档案与回访任务；支持接单、更新救助进度、提交回访记录。
8. **个人中心：** 用户可维护昵称、头像、联系方式、个人简介与密码等基础资料。



## 管理员端

1. **控制台：** 统计救助线索、救助工单、宠物档案、领养申请、回访任务、普通用户、志愿者和领养池等核心指标，并通过图表展示月度救助、申请和回访状态。
2. **用户管理：** 管理普通用户、志愿者、救助站人员等账号信息，支持账号检索、编辑、启停与角色区分。
3. **救助站管理：** 维护救助站名称、地址、联系人、联系电话、服务区域和状态，为线索派单与宠物安置提供基础数据。
4. **线索审核：** 查看用户提交的救助线索，支持审核通过、驳回、分派救助站和志愿者，并推动生成救助工单。
5. **工单调度：** 管理救助工单生命周期，覆盖待接单、处理中、已送医、已安置、待结案、已结案等状态；支持重派志愿者与结案建档。
6. **宠物档案：** 维护宠物名称、类型、品种、性别、年龄、健康状态、救助经历、安置信息、领养状态与发布状态。
7. **领养审核：** 审核用户提交的领养申请，记录审核意见；通过后可联动生成电子协议和回访计划。
8. **协议管理：** 管理电子领养协议状态、签署时间、协议内容和关联宠物、领养人、救助站信息。
9. **回访管理：** 维护回访计划、回访任务和回访记录；支持任务指派、记录审核、风险等级与异常预警。
10. **系统运营：** 管理轮播图、公告、角色权限、系统配置、医疗记录、审核留档和操作日志，便于系统运营与审计追踪。



## 用户端界面示意

![首页](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251001.png)

![领养大厅](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251002.png)

![用户端登录](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251003.png)

![救助线索](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251004.png)

![领养申请与协议](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251005.png)

![回访反馈](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251006.png)

![志愿者工作台](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251007.png)



## 管理员端界面示意

![管理端登录](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251008.png)

![管理端控制台](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251009.png)

![线索审核](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251010.png)

![工单调度](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251011.png)

![宠物档案](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251012.png)

![领养审核](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251013.png)

![回访任务](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251014.png)

![用户管理](https://yunzhuceshi.oss-cn-beijing.aliyuncs.com/typoraImg/20260525154251015.png)
