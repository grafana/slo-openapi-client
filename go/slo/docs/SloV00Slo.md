# SloV00Slo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Alerting** | Pointer to [**SloV00Alerting**](SloV00Alerting.md) | Configures the alerting rules that will be generated for each time window associated with the SLO. Grafana SLOs can generate alerts when the short-term error budget burn is very high, the long-term error budget burn rate is high, or when the remaining error budget is below a certain threshold. | [optional] 
**CustomDashboardUid** | Pointer to **string** | An optional dashboard UID that overrides the generated dashboard link. When set, this UID is used instead of the default generated SLO dashboard for alert annotations, the info recording-rule label, and the API/UI dashboard link. | [optional] 
**Description** | **string** | is a free-text field that can provide more context to an SLO. It is shown on SLO drill-down dashboards and in hover text on the SLO summary dashboard. | 
**DestinationDatasource** | Pointer to [**SloV00DestinationDatasource**](SloV00DestinationDatasource.md) | The datasource where recorded metrics will be stored. For a Mimir or other ruler-api implementing datasource, this is also the source of the metrics. For a &#x60;grafanaQueries&#x60; query, this should be set to &#x60;grafanacloud-prom&#x60; | [optional] 
**Folder** | Pointer to [**SloV00Folder**](SloV00Folder.md) |  | [optional] 
**Labels** | Pointer to [**[]SloV00Label**](SloV00Label.md) | Any additional labels that will be attached to all metrics generated from the query. These labels are useful for grouping SLOs in dashboard views that you create by hand. The key must match the prometheus label requirements regex: \&quot;^[a-zA-Z_][a-zA-Z0-9_]*$\&quot; | [optional] 
**Name** | **string** | should be a short description of your indicator. Consider names like \&quot;API Availability\&quot; | 
**Objectives** | [**[]SloV00Objective**](SloV00Objective.md) | You can have multiple time windows and objectives associated with an SLO. Over each rolling time window, the remaining error budget will be calculated, and separate alerts can be generated for each time window based on the SLO burn rate or remaining error budget. | 
**Query** | [**SloV00Query**](SloV00Query.md) | describes the indicator that will be measured against the objective. The main query types are: 1. Ratio Queries provide a successMetric and totalMetric whose ratio is the SLI. 2. Threshold Queries provide a thresholdMetric and a threshold. The    SLI is the boolean result of evaluating the threshold. 3. Freeform Queries supply a single freeFormQuery string that is    evaluated to produce the SLI output. The value should range between 0    and 1.0. Freeform queries should include a time variable named    either &#x60;$__rate_interval&#x60;,&#x60;$__interval&#x60; or &#x60;$__range&#x60;. This will be used by the    tool to evaluate the burn rate of an SLO over various time    windows. Queries that don&#39;t include this interval will have    sensitive and imprecise alerting. Additionally, \&quot;groupByLabels\&quot; are used in ratio and threshold queries to define how to group series for evaluation. They are discarded for freeform queries. | 
**ReadOnly** | Pointer to [**SloV00ReadOnly**](SloV00ReadOnly.md) | Contains fields that are read-only and can&#39;t be set by the user. | [optional] 
**SearchExpression** | Pointer to **string** | A Knowledge Graph search expression, scoping this SLO to the set of entities that match it. When set, the SLO list and performance pages offer a link into the Asserts RCA workbench, and the generated burn-rate alert rules carry a workbench_troubleshoot_url annotation pointing at the same view. Must be non-empty if set. | [optional] 
**Uuid** | **string** | A unique, random identifier. This value will also be the name of the resource stored in the API server. Must be set for a PUT. | 

## Methods

### NewSloV00Slo

`func NewSloV00Slo(description string, name string, objectives []SloV00Objective, query SloV00Query, uuid string, ) *SloV00Slo`

NewSloV00Slo instantiates a new SloV00Slo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00SloWithDefaults

`func NewSloV00SloWithDefaults() *SloV00Slo`

NewSloV00SloWithDefaults instantiates a new SloV00Slo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlerting

`func (o *SloV00Slo) GetAlerting() SloV00Alerting`

GetAlerting returns the Alerting field if non-nil, zero value otherwise.

### GetAlertingOk

`func (o *SloV00Slo) GetAlertingOk() (*SloV00Alerting, bool)`

GetAlertingOk returns a tuple with the Alerting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlerting

`func (o *SloV00Slo) SetAlerting(v SloV00Alerting)`

SetAlerting sets Alerting field to given value.

### HasAlerting

`func (o *SloV00Slo) HasAlerting() bool`

HasAlerting returns a boolean if a field has been set.

### GetCustomDashboardUid

`func (o *SloV00Slo) GetCustomDashboardUid() string`

GetCustomDashboardUid returns the CustomDashboardUid field if non-nil, zero value otherwise.

### GetCustomDashboardUidOk

`func (o *SloV00Slo) GetCustomDashboardUidOk() (*string, bool)`

GetCustomDashboardUidOk returns a tuple with the CustomDashboardUid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomDashboardUid

`func (o *SloV00Slo) SetCustomDashboardUid(v string)`

SetCustomDashboardUid sets CustomDashboardUid field to given value.

### HasCustomDashboardUid

`func (o *SloV00Slo) HasCustomDashboardUid() bool`

HasCustomDashboardUid returns a boolean if a field has been set.

### GetDescription

`func (o *SloV00Slo) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SloV00Slo) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SloV00Slo) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetDestinationDatasource

`func (o *SloV00Slo) GetDestinationDatasource() SloV00DestinationDatasource`

GetDestinationDatasource returns the DestinationDatasource field if non-nil, zero value otherwise.

### GetDestinationDatasourceOk

`func (o *SloV00Slo) GetDestinationDatasourceOk() (*SloV00DestinationDatasource, bool)`

GetDestinationDatasourceOk returns a tuple with the DestinationDatasource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationDatasource

`func (o *SloV00Slo) SetDestinationDatasource(v SloV00DestinationDatasource)`

SetDestinationDatasource sets DestinationDatasource field to given value.

### HasDestinationDatasource

`func (o *SloV00Slo) HasDestinationDatasource() bool`

HasDestinationDatasource returns a boolean if a field has been set.

### GetFolder

`func (o *SloV00Slo) GetFolder() SloV00Folder`

GetFolder returns the Folder field if non-nil, zero value otherwise.

### GetFolderOk

`func (o *SloV00Slo) GetFolderOk() (*SloV00Folder, bool)`

GetFolderOk returns a tuple with the Folder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFolder

`func (o *SloV00Slo) SetFolder(v SloV00Folder)`

SetFolder sets Folder field to given value.

### HasFolder

`func (o *SloV00Slo) HasFolder() bool`

HasFolder returns a boolean if a field has been set.

### GetLabels

`func (o *SloV00Slo) GetLabels() []SloV00Label`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *SloV00Slo) GetLabelsOk() (*[]SloV00Label, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *SloV00Slo) SetLabels(v []SloV00Label)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *SloV00Slo) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetName

`func (o *SloV00Slo) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SloV00Slo) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SloV00Slo) SetName(v string)`

SetName sets Name field to given value.


### GetObjectives

`func (o *SloV00Slo) GetObjectives() []SloV00Objective`

GetObjectives returns the Objectives field if non-nil, zero value otherwise.

### GetObjectivesOk

`func (o *SloV00Slo) GetObjectivesOk() (*[]SloV00Objective, bool)`

GetObjectivesOk returns a tuple with the Objectives field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectives

`func (o *SloV00Slo) SetObjectives(v []SloV00Objective)`

SetObjectives sets Objectives field to given value.


### GetQuery

`func (o *SloV00Slo) GetQuery() SloV00Query`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *SloV00Slo) GetQueryOk() (*SloV00Query, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *SloV00Slo) SetQuery(v SloV00Query)`

SetQuery sets Query field to given value.


### GetReadOnly

`func (o *SloV00Slo) GetReadOnly() SloV00ReadOnly`

GetReadOnly returns the ReadOnly field if non-nil, zero value otherwise.

### GetReadOnlyOk

`func (o *SloV00Slo) GetReadOnlyOk() (*SloV00ReadOnly, bool)`

GetReadOnlyOk returns a tuple with the ReadOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadOnly

`func (o *SloV00Slo) SetReadOnly(v SloV00ReadOnly)`

SetReadOnly sets ReadOnly field to given value.

### HasReadOnly

`func (o *SloV00Slo) HasReadOnly() bool`

HasReadOnly returns a boolean if a field has been set.

### GetSearchExpression

`func (o *SloV00Slo) GetSearchExpression() string`

GetSearchExpression returns the SearchExpression field if non-nil, zero value otherwise.

### GetSearchExpressionOk

`func (o *SloV00Slo) GetSearchExpressionOk() (*string, bool)`

GetSearchExpressionOk returns a tuple with the SearchExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchExpression

`func (o *SloV00Slo) SetSearchExpression(v string)`

SetSearchExpression sets SearchExpression field to given value.

### HasSearchExpression

`func (o *SloV00Slo) HasSearchExpression() bool`

HasSearchExpression returns a boolean if a field has been set.

### GetUuid

`func (o *SloV00Slo) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *SloV00Slo) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *SloV00Slo) SetUuid(v string)`

SetUuid sets Uuid field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


