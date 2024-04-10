The `device` REST API provides access to manage tasks, jobs, etc.

The majority of these endpoints require authentication (unless otherwise specified) by including the header `Authorization: Bearer <access-token>`, the access token can be retrieved using the _login_ endpoint of the [`user` HTTP API](https://github.com/02JanDal/pyluba/wiki/user-HTTP-API).

The base path for all endpoints is `https://domestic.mammotion.com/device-server/v1/`.

The body for POST/PUT requests is JSON unless otherwise specified.

Most of this information is extracted from the `com.agilexrobotics.api` package of the APK.

# Endpoints

## POST `/devices/version/check`

Body: `{ "deviceIds": [...] }`

## POST `/user/task` (query task list)

Body: `GetTaskDetailBean`

## POST `/task/page` (query task list)

Query parameters: ???

## POST `/task` (add task)

Body: `AddTaskBean`

## DELETE `/task/{id}` (delete task)

## POST `/task/job` (add job)

Body: `AddJobBean`

## GET `/task/{id}` (task detail)

Response body: `TaskDetailResponseBean`

## PUT `/task` (amend task)

Body: `AmendTaskBean`

## PUT `/task/{id}` (amend job)

Body: `AmendJobBean`

## DELETE `/task/job/{jobId}` (delete job)

## POST `/task/job/obstacle` (add obstacle)

Body: `AddObstacleBean`

## PUT `/task/job/obstacle` (amend obstacle)

Body: `AddObstacleBean`

## POST `/job/plan` (add job plan)

Body: `JobPlanReqBean`

## PUT `/job/plan` (amend job plan)

Body: `JobPlanReqBean`

## DELETE `/job/plan/{id}` (delete job plan)

## DELETE `/job/plan` (delete job plan)

Body: `DeletePlanReqBean`

## POST `/search` (search job plan)

Body: `SearchJobPlanReqBean`

Response body: `JobPlanListResponseBean`

## POST `/device/sync/result` (device date sync)

Body: `DeviceDateSyncRequestBean`

## POST `/ota/device/upgrade` (device upgrade)

Body: `UpgradeBean`

## POST `/device/task` (clear device task)

Body: `ClearDeviceTaskRequstBean`

## POST `/device/unable-time` (unable job plan)

Body: `UserDeviceUnableTimeReq`

Response body: `UserDeviceUnableTimeResponseBean`

## DELETE `/device/unable-time` (delete unable job plan)

_missing path variable?_

## POST `/device/unable-time/search` (search unable job plan)

_missing path variable?_