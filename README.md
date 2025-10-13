## @gridly/client@1.5.0

This generator creates TypeScript/JavaScript client that utilizes [axios](https://github.com/axios/axios). The generated Node module can be used in the following environments:

Environment
* Node.js
* Webpack
* Browserify

Language level
* ES5 - you must have a Promises/A+ library installed
* ES6

Module system
* CommonJS
* ES6 module system

It can be used in both TypeScript and JavaScript. In TypeScript, the definition will be automatically resolved via `package.json`. ([Reference](https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html))

### Building

To build and compile the typescript sources to javascript use:
```
npm install
npm run build
```

### Publishing

First build the package then run `npm publish`

### Consuming

navigate to the folder of your consuming project and run one of the following commands.

_published:_

```
npm install @gridly/client@1.5.0 --save
```

_unPublished (not recommended):_

```
npm install PATH_TO_GENERATED_PACKAGE --save
```

### Documentation for API Endpoints

All URIs are relative to *https://api.gridly.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AutomationApi* | [**bulkTrigger**](docs/AutomationApi.md#bulktrigger) | **POST** /v1/automations/trigger | 
*AutomationApi* | [**get**](docs/AutomationApi.md#get) | **GET** /v1/automations/{automationId} | 
*AutomationApi* | [**getExecution**](docs/AutomationApi.md#getexecution) | **GET** /v1/automations/{automationId}/executions/{executionId} | 
*AutomationApi* | [**getExecutions**](docs/AutomationApi.md#getexecutions) | **GET** /v1/automations/{automationId}/executions | 
*AutomationApi* | [**list**](docs/AutomationApi.md#list) | **GET** /v1/automations | 
*AutomationApi* | [**trigger**](docs/AutomationApi.md#trigger) | **POST** /v1/automations/{automationId}/trigger | 
*BranchApi* | [**_delete**](docs/BranchApi.md#_delete) | **DELETE** /v1/branches/{branchId} | delete
*BranchApi* | [**create**](docs/BranchApi.md#create) | **POST** /v1/branches | create
*BranchApi* | [**createDiffCheck**](docs/BranchApi.md#creatediffcheck) | **POST** /v1/branches/diffcheck | createDiffCheck
*BranchApi* | [**get**](docs/BranchApi.md#get) | **GET** /v1/branches/{branchId} | get
*BranchApi* | [**getDiffCheck**](docs/BranchApi.md#getdiffcheck) | **GET** /v1/branches/diffcheck/{taskId} | getDiffCheck
*BranchApi* | [**list**](docs/BranchApi.md#list) | **GET** /v1/branches | list
*BranchApi* | [**merge**](docs/BranchApi.md#merge) | **POST** /v1/branches/{branchId}/merge | merge
*CdnApi* | [**list**](docs/CdnApi.md#list) | **GET** /v1/cdns | list
*CdnApi* | [**publish**](docs/CdnApi.md#publish) | **PUT** /v1/cdns/{cdnId}/publish | publish
*CdnApi* | [**unPublish**](docs/CdnApi.md#unpublish) | **PUT** /v1/cdns/{cdnId}/unpublish | unPublish
*DatabaseApi* | [**_delete**](docs/DatabaseApi.md#_delete) | **DELETE** /v1/databases/{dbId} | delete
*DatabaseApi* | [**create**](docs/DatabaseApi.md#create) | **POST** /v1/databases | create
*DatabaseApi* | [**duplicate**](docs/DatabaseApi.md#duplicate) | **POST** /v1/databases/{dbId}/duplicate | duplicate
*DatabaseApi* | [**get**](docs/DatabaseApi.md#get) | **GET** /v1/databases/{dbId} | get
*DatabaseApi* | [**list**](docs/DatabaseApi.md#list) | **GET** /v1/databases | list
*DatabaseApi* | [**update**](docs/DatabaseApi.md#update) | **PUT** /v1/databases/{dbId} | update
*GlossaryApi* | [**_delete**](docs/GlossaryApi.md#_delete) | **DELETE** /v1/glossaries/{id} | Delete a glossary
*GlossaryApi* | [**create**](docs/GlossaryApi.md#create) | **POST** /v1/glossaries | Create a new glossary
*GlossaryApi* | [**exportFile**](docs/GlossaryApi.md#exportfile) | **GET** /v1/glossaries/{id}/export | Export a glossary
*GlossaryApi* | [**get**](docs/GlossaryApi.md#get) | **GET** /v1/glossaries/{id} | Get glossary info
*GlossaryApi* | [**getAll**](docs/GlossaryApi.md#getall) | **GET** /v1/glossaries | List all glossaries
*GlossaryApi* | [**importFile**](docs/GlossaryApi.md#importfile) | **POST** /v1/glossaries/{id}/import | Import a glossary from file
*GlossaryApi* | [**update**](docs/GlossaryApi.md#update) | **PUT** /v1/glossaries/{id} | Update glossary info
*GridApi* | [**_delete**](docs/GridApi.md#_delete) | **DELETE** /v1/grids/{gridId} | delete
*GridApi* | [**create**](docs/GridApi.md#create) | **POST** /v1/grids | create
*GridApi* | [**createCategory**](docs/GridApi.md#createcategory) | **POST** /v1/grids/{gridId}/settings/categories | createCategory
*GridApi* | [**deleteCategory**](docs/GridApi.md#deletecategory) | **DELETE** /v1/grids/{gridId}/settings/categories/{categoryId} | deleteCategory
*GridApi* | [**deleteFile**](docs/GridApi.md#deletefile) | **DELETE** /v1/grids/{gridId}/settings/categories/{categoryId}/files/{fileId} | deleteFile
*GridApi* | [**get**](docs/GridApi.md#get) | **GET** /v1/grids/{gridId} | get
*GridApi* | [**getSetting**](docs/GridApi.md#getsetting) | **GET** /v1/grids/{gridId}/settings | getSetting
*GridApi* | [**list**](docs/GridApi.md#list) | **GET** /v1/grids | list
*GridApi* | [**listFiles**](docs/GridApi.md#listfiles) | **GET** /v1/grids/{gridId}/settings/files | listFiles
*GridApi* | [**listTemplateGrids**](docs/GridApi.md#listtemplategrids) | **GET** /v1/template-grids | listTemplateGrids
*GridApi* | [**update**](docs/GridApi.md#update) | **PATCH** /v1/grids/{gridId} | update
*GridApi* | [**updateCategory**](docs/GridApi.md#updatecategory) | **PUT** /v1/grids/{gridId}/settings/categories/{categoryId} | updateCategory
*GridApi* | [**updateSetting**](docs/GridApi.md#updatesetting) | **PATCH** /v1/grids/{gridId}/settings | updateSetting
*GridApi* | [**uploadSettingFile**](docs/GridApi.md#uploadsettingfile) | **POST** /v1/grids/{gridId}/settings/categories/{categoryId}/files | uploadSettingFile
*LocaleApi* | [**create**](docs/LocaleApi.md#create) | **GET** /v1/locales/all | create
*LqaModelApi* | [**getLQAModel**](docs/LqaModelApi.md#getlqamodel) | **GET** /v1/lqa-models | Get default lqa model
*PathApi* | [**_delete**](docs/PathApi.md#_delete) | **DELETE** /v1/views/{viewId}/paths | delete
*PathApi* | [**create**](docs/PathApi.md#create) | **POST** /v1/views/{viewId}/paths | create
*PathApi* | [**list**](docs/PathApi.md#list) | **GET** /v1/views/{viewId}/paths/tree | list
*PathApi* | [**move**](docs/PathApi.md#move) | **POST** /v1/views/{viewId}/paths/move | move
*PathApi* | [**update**](docs/PathApi.md#update) | **PUT** /v1/views/{viewId}/paths/{path} | update
*PathApi* | [**updatePathNode**](docs/PathApi.md#updatepathnode) | **PUT** /v1/views/{viewId}/paths | updatePathNode
*ProjectApi* | [**_delete**](docs/ProjectApi.md#_delete) | **DELETE** /v1/projects/{projectId} | delete
*ProjectApi* | [**create**](docs/ProjectApi.md#create) | **POST** /v1/projects | create
*ProjectApi* | [**findOne**](docs/ProjectApi.md#findone) | **GET** /v1/projects/{projectId} | findOne
*ProjectApi* | [**list**](docs/ProjectApi.md#list) | **GET** /v1/projects | list
*ProjectApi* | [**update**](docs/ProjectApi.md#update) | **PUT** /v1/projects/{projectId} | update
*RecordApi* | [**_delete**](docs/RecordApi.md#_delete) | **DELETE** /v1/views/{viewId}/records | delete
*RecordApi* | [**create**](docs/RecordApi.md#create) | **POST** /v1/views/{viewId}/records | create
*RecordApi* | [**downloadRecordHistories**](docs/RecordApi.md#downloadrecordhistories) | **GET** /v1/views/{viewId}/record-histories/export/{taskId} | downloadRecordHistories
*RecordApi* | [**exportRecordHistories**](docs/RecordApi.md#exportrecordhistories) | **POST** /v1/views/{viewId}/record-histories/export | exportRecordHistories
*RecordApi* | [**fetch**](docs/RecordApi.md#fetch) | **GET** /v1/views/{viewId}/records | fetch
*RecordApi* | [**fetchHistories**](docs/RecordApi.md#fetchhistories) | **GET** /v1/views/{viewId}/records/{recordId}/histories | fetchHistories
*RecordApi* | [**update**](docs/RecordApi.md#update) | **PATCH** /v1/views/{viewId}/records | update
*RecordApi* | [**updateRecord**](docs/RecordApi.md#updaterecord) | **PATCH** /v1/views/{viewId}/records/{id} | updateRecord
*ShareViewApi* | [**_delete**](docs/ShareViewApi.md#_delete) | **DELETE** /v1/views/{viewId}/shares | delete
*ShareViewApi* | [**create**](docs/ShareViewApi.md#create) | **PUT** /v1/views/{viewId}/shares | create
*ShareViewApi* | [**get**](docs/ShareViewApi.md#get) | **GET** /v1/views/{viewId}/shares | get
*TaskApi* | [**get**](docs/TaskApi.md#get) | **GET** /v1/tasks/{taskId} | get
*TransmemApi* | [**_delete**](docs/TransmemApi.md#_delete) | **DELETE** /v1/transmems/{tmId} | Delete a translation memory by id
*TransmemApi* | [**_export**](docs/TransmemApi.md#_export) | **GET** /v1/transmems/{tmId}/export | Export translation memory tmx file
*TransmemApi* | [**cleanup**](docs/TransmemApi.md#cleanup) | **PUT** /v1/transmems/{tmId}/cleanup | Erases all the translation data of the provided tmId
*TransmemApi* | [**create**](docs/TransmemApi.md#create) | **POST** /v1/transmems | Create a new translation memory
*TransmemApi* | [**createWithFile**](docs/TransmemApi.md#createwithfile) | **POST** /v1/transmems/upload | Create a new translation memory by uploading tmx file
*TransmemApi* | [**get**](docs/TransmemApi.md#get) | **GET** /v1/transmems/{tmId} | Get translation memory info by id
*TransmemApi* | [**importTmx**](docs/TransmemApi.md#importtmx) | **POST** /v1/transmems/{tmId}/import | Import a translation memory from tmx file
*TransmemApi* | [**listTM**](docs/TransmemApi.md#listtm) | **GET** /v1/transmems | List all available translation memories or create default one if there is no translation memory
*TransmemApi* | [**update**](docs/TransmemApi.md#update) | **PUT** /v1/transmems/{tmId} | Update a translation memory
*ViewApi* | [**_delete**](docs/ViewApi.md#_delete) | **DELETE** /v1/views/{viewId} | delete
*ViewApi* | [**_export**](docs/ViewApi.md#_export) | **GET** /v1/views/{viewId}/export | export
*ViewApi* | [**create**](docs/ViewApi.md#create) | **POST** /v1/views | create
*ViewApi* | [**get**](docs/ViewApi.md#get) | **GET** /v1/views/{viewId} | get
*ViewApi* | [**getStatistic**](docs/ViewApi.md#getstatistic) | **GET** /v1/views/{viewId}/statistic | getStatistic
*ViewApi* | [**importView**](docs/ViewApi.md#importview) | **POST** /v1/views/{viewId}/import | importView
*ViewApi* | [**list**](docs/ViewApi.md#list) | **GET** /v1/views | list
*ViewApi* | [**merge**](docs/ViewApi.md#merge) | **POST** /v1/views/{viewId}/merge | merge
*ViewColumnApi* | [**_delete**](docs/ViewColumnApi.md#_delete) | **DELETE** /v1/views/{viewId}/columns/{columnId} | delete
*ViewColumnApi* | [**add**](docs/ViewColumnApi.md#add) | **POST** /v1/views/{viewId}/columns/{columnId}/add | add
*ViewColumnApi* | [**bulkCreate**](docs/ViewColumnApi.md#bulkcreate) | **POST** /v1/views/{viewId}/columns/bulk | bulkCreate
*ViewColumnApi* | [**create**](docs/ViewColumnApi.md#create) | **POST** /v1/views/{viewId}/columns | create
*ViewColumnApi* | [**get**](docs/ViewColumnApi.md#get) | **GET** /v1/views/{viewId}/columns/{columnId} | get
*ViewColumnApi* | [**remove**](docs/ViewColumnApi.md#remove) | **POST** /v1/views/{viewId}/columns/{columnId}/remove | remove
*ViewColumnApi* | [**update**](docs/ViewColumnApi.md#update) | **PATCH** /v1/views/{viewId}/columns/{columnId} | update
*ViewDependencyApi* | [**_delete**](docs/ViewDependencyApi.md#_delete) | **DELETE** /v1/views/{viewId}/dependencies | delete
*ViewDependencyApi* | [**create**](docs/ViewDependencyApi.md#create) | **POST** /v1/views/{viewId}/dependencies | create
*ViewDependencyApi* | [**deleteById**](docs/ViewDependencyApi.md#deletebyid) | **DELETE** /v1/views/{viewId}/dependencies/{dependencyId} | deleteById
*ViewDependencyApi* | [**get**](docs/ViewDependencyApi.md#get) | **GET** /v1/views/{viewId}/dependencies/{dependencyId} | get
*ViewDependencyApi* | [**list**](docs/ViewDependencyApi.md#list) | **GET** /v1/views/{viewId}/dependencies | list
*ViewDependencyApi* | [**update**](docs/ViewDependencyApi.md#update) | **PUT** /v1/views/{viewId}/dependencies/{dependencyId} | update
*ViewFileApi* | [**_delete**](docs/ViewFileApi.md#_delete) | **DELETE** /v1/views/{viewId}/files | delete
*ViewFileApi* | [**download**](docs/ViewFileApi.md#download) | **GET** /v1/views/{viewId}/files/{fileId} | download
*ViewFileApi* | [**upload**](docs/ViewFileApi.md#upload) | **POST** /v1/views/{viewId}/files | upload
*ViewFileApi* | [**uploadZip**](docs/ViewFileApi.md#uploadzip) | **POST** /v1/views/{viewId}/files/zip | uploadZip


### Documentation For Models

 - [AddViewColumn](docs/AddViewColumn.md)
 - [Automation](docs/Automation.md)
 - [AutomationNode](docs/AutomationNode.md)
 - [AutomationTrigger](docs/AutomationTrigger.md)
 - [Branch](docs/Branch.md)
 - [BranchDiffCell](docs/BranchDiffCell.md)
 - [BranchDiffRecord](docs/BranchDiffRecord.md)
 - [BulkExecutionTriggerRequest](docs/BulkExecutionTriggerRequest.md)
 - [CDN](docs/CDN.md)
 - [Cell](docs/Cell.md)
 - [CellHistory](docs/CellHistory.md)
 - [ColumnReference](docs/ColumnReference.md)
 - [ColumnStatistic](docs/ColumnStatistic.md)
 - [CreateBranch](docs/CreateBranch.md)
 - [CreateColumn](docs/CreateColumn.md)
 - [CreateDatabase](docs/CreateDatabase.md)
 - [CreateDependency](docs/CreateDependency.md)
 - [CreateFileCategory](docs/CreateFileCategory.md)
 - [CreateGlossary](docs/CreateGlossary.md)
 - [CreateGrid](docs/CreateGrid.md)
 - [CreatePath](docs/CreatePath.md)
 - [CreateProject](docs/CreateProject.md)
 - [CreateShareView](docs/CreateShareView.md)
 - [CreateTransMem](docs/CreateTransMem.md)
 - [CreateView](docs/CreateView.md)
 - [Database](docs/Database.md)
 - [DateTimeFormat](docs/DateTimeFormat.md)
 - [DeleteDependency](docs/DeleteDependency.md)
 - [DeleteFile](docs/DeleteFile.md)
 - [DeletePath](docs/DeletePath.md)
 - [DeleteRecord](docs/DeleteRecord.md)
 - [Dependency](docs/Dependency.md)
 - [ExecutionResponse](docs/ExecutionResponse.md)
 - [ExecutionTriggerRequest](docs/ExecutionTriggerRequest.md)
 - [ExportFileHeader](docs/ExportFileHeader.md)
 - [ExportGlossaryFormat](docs/ExportGlossaryFormat.md)
 - [ExportRecordHistory](docs/ExportRecordHistory.md)
 - [ExportTransMemFormat](docs/ExportTransMemFormat.md)
 - [FetchFileOption](docs/FetchFileOption.md)
 - [FetchRecordHistoryRequest](docs/FetchRecordHistoryRequest.md)
 - [FileCategory](docs/FileCategory.md)
 - [FileInfoResponse](docs/FileInfoResponse.md)
 - [FileType](docs/FileType.md)
 - [FilterField](docs/FilterField.md)
 - [Formula](docs/Formula.md)
 - [Glossary](docs/Glossary.md)
 - [GlossaryProject](docs/GlossaryProject.md)
 - [Grid](docs/Grid.md)
 - [GridSetting](docs/GridSetting.md)
 - [Group](docs/Group.md)
 - [ImportGlossaryOption](docs/ImportGlossaryOption.md)
 - [LQAModelCategoryResponse](docs/LQAModelCategoryResponse.md)
 - [LQAModelProjectResponse](docs/LQAModelProjectResponse.md)
 - [LQAModelResponse](docs/LQAModelResponse.md)
 - [LQAModelSeverityResponse](docs/LQAModelSeverityResponse.md)
 - [LQAModelStatus](docs/LQAModelStatus.md)
 - [LQAModelSubCategoryResponse](docs/LQAModelSubCategoryResponse.md)
 - [LengthLimitSetting](docs/LengthLimitSetting.md)
 - [MergeBranchRequest](docs/MergeBranchRequest.md)
 - [MergeCellConflict](docs/MergeCellConflict.md)
 - [MergeRecordConflict](docs/MergeRecordConflict.md)
 - [MergeRecordOption](docs/MergeRecordOption.md)
 - [MovePath](docs/MovePath.md)
 - [NumberFormat](docs/NumberFormat.md)
 - [PathList](docs/PathList.md)
 - [PathNode](docs/PathNode.md)
 - [PathSingle](docs/PathSingle.md)
 - [Project](docs/Project.md)
 - [ProjectDetail](docs/ProjectDetail.md)
 - [Record](docs/Record.md)
 - [RecordHistory](docs/RecordHistory.md)
 - [RecordIdentifierWrapper](docs/RecordIdentifierWrapper.md)
 - [Reference](docs/Reference.md)
 - [ReferencedColumn](docs/ReferencedColumn.md)
 - [ReferencedGrid](docs/ReferencedGrid.md)
 - [Selection](docs/Selection.md)
 - [SelectionOption](docs/SelectionOption.md)
 - [SetCell](docs/SetCell.md)
 - [SetRecord](docs/SetRecord.md)
 - [SettingFile](docs/SettingFile.md)
 - [ShareView](docs/ShareView.md)
 - [SubCategorySeverityResponse](docs/SubCategorySeverityResponse.md)
 - [Task](docs/Task.md)
 - [TransMem](docs/TransMem.md)
 - [TranslationCount](docs/TranslationCount.md)
 - [TranslationStatus](docs/TranslationStatus.md)
 - [UpdateCategory](docs/UpdateCategory.md)
 - [UpdateColumn](docs/UpdateColumn.md)
 - [UpdateDatabase](docs/UpdateDatabase.md)
 - [UpdateDependency](docs/UpdateDependency.md)
 - [UpdateGlossary](docs/UpdateGlossary.md)
 - [UpdateGrid](docs/UpdateGrid.md)
 - [UpdateGridSetting](docs/UpdateGridSetting.md)
 - [UpdatePath](docs/UpdatePath.md)
 - [UpdateProject](docs/UpdateProject.md)
 - [UpdateTransMem](docs/UpdateTransMem.md)
 - [UploadSettingFileRequest](docs/UploadSettingFileRequest.md)
 - [UploadedFile](docs/UploadedFile.md)
 - [View](docs/View.md)
 - [ViewColumn](docs/ViewColumn.md)
 - [ViewStatistic](docs/ViewStatistic.md)


<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="ApiKey"></a>
### ApiKey

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

