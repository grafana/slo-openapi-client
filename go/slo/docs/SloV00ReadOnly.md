# SloV00ReadOnly

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowedActions** | Pointer to **[]string** | describes the allowed actions on a SLO (read, write) | [optional] 
**CreationTimestamp** | **int64** | Creation timestamp in Unix Milliseconds | 
**DrillDownDashboardRef** | Pointer to [**SloV00DashboardRef**](SloV00DashboardRef.md) |  | [optional] 
**MaintenanceEvents** | Pointer to [**[]SloV00MaintenanceEvent**](SloV00MaintenanceEvent.md) | Maintenance windows currently associated with this SLO. Sorted by name for stable ordering. Empty or absent when no windows are associated. | [optional] 
**ParsesAsRatio** | Pointer to **bool** | indicates if the SLO parses as a Ratio query | [optional] 
**Provenance** | Pointer to **string** | describes the provenance of the creation request, used to indicate As-Code created SLOs | [optional] 
**SourceDatasource** | Pointer to [**SloV00DestinationDatasource**](SloV00DestinationDatasource.md) | The datasource from which the metrics are sourced, for BigTent SLOs this can be different from the destinationDatasource For Mimir SLOs, this will be the same as the destinationDatasource | [optional] 
**Status** | Pointer to [**SloV00Status**](SloV00Status.md) | The creation, update, or deletion status of the SLO subresources. The possible values are: - creating: The SLO is being created. - created: The SLO has been created. - updating: The SLO is being updated. - updated: The SLO has been updated. - deleting: The SLO is being deleted. - unknown: The SLO state could not be determined. - error: The SLO has encountered an error during creation, update, or deletion.  The error message will be in the status message. | [optional] 

## Methods

### NewSloV00ReadOnly

`func NewSloV00ReadOnly(creationTimestamp int64, ) *SloV00ReadOnly`

NewSloV00ReadOnly instantiates a new SloV00ReadOnly object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00ReadOnlyWithDefaults

`func NewSloV00ReadOnlyWithDefaults() *SloV00ReadOnly`

NewSloV00ReadOnlyWithDefaults instantiates a new SloV00ReadOnly object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAllowedActions

`func (o *SloV00ReadOnly) GetAllowedActions() []string`

GetAllowedActions returns the AllowedActions field if non-nil, zero value otherwise.

### GetAllowedActionsOk

`func (o *SloV00ReadOnly) GetAllowedActionsOk() (*[]string, bool)`

GetAllowedActionsOk returns a tuple with the AllowedActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedActions

`func (o *SloV00ReadOnly) SetAllowedActions(v []string)`

SetAllowedActions sets AllowedActions field to given value.

### HasAllowedActions

`func (o *SloV00ReadOnly) HasAllowedActions() bool`

HasAllowedActions returns a boolean if a field has been set.

### GetCreationTimestamp

`func (o *SloV00ReadOnly) GetCreationTimestamp() int64`

GetCreationTimestamp returns the CreationTimestamp field if non-nil, zero value otherwise.

### GetCreationTimestampOk

`func (o *SloV00ReadOnly) GetCreationTimestampOk() (*int64, bool)`

GetCreationTimestampOk returns a tuple with the CreationTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreationTimestamp

`func (o *SloV00ReadOnly) SetCreationTimestamp(v int64)`

SetCreationTimestamp sets CreationTimestamp field to given value.


### GetDrillDownDashboardRef

`func (o *SloV00ReadOnly) GetDrillDownDashboardRef() SloV00DashboardRef`

GetDrillDownDashboardRef returns the DrillDownDashboardRef field if non-nil, zero value otherwise.

### GetDrillDownDashboardRefOk

`func (o *SloV00ReadOnly) GetDrillDownDashboardRefOk() (*SloV00DashboardRef, bool)`

GetDrillDownDashboardRefOk returns a tuple with the DrillDownDashboardRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDrillDownDashboardRef

`func (o *SloV00ReadOnly) SetDrillDownDashboardRef(v SloV00DashboardRef)`

SetDrillDownDashboardRef sets DrillDownDashboardRef field to given value.

### HasDrillDownDashboardRef

`func (o *SloV00ReadOnly) HasDrillDownDashboardRef() bool`

HasDrillDownDashboardRef returns a boolean if a field has been set.

### GetMaintenanceEvents

`func (o *SloV00ReadOnly) GetMaintenanceEvents() []SloV00MaintenanceEvent`

GetMaintenanceEvents returns the MaintenanceEvents field if non-nil, zero value otherwise.

### GetMaintenanceEventsOk

`func (o *SloV00ReadOnly) GetMaintenanceEventsOk() (*[]SloV00MaintenanceEvent, bool)`

GetMaintenanceEventsOk returns a tuple with the MaintenanceEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaintenanceEvents

`func (o *SloV00ReadOnly) SetMaintenanceEvents(v []SloV00MaintenanceEvent)`

SetMaintenanceEvents sets MaintenanceEvents field to given value.

### HasMaintenanceEvents

`func (o *SloV00ReadOnly) HasMaintenanceEvents() bool`

HasMaintenanceEvents returns a boolean if a field has been set.

### GetParsesAsRatio

`func (o *SloV00ReadOnly) GetParsesAsRatio() bool`

GetParsesAsRatio returns the ParsesAsRatio field if non-nil, zero value otherwise.

### GetParsesAsRatioOk

`func (o *SloV00ReadOnly) GetParsesAsRatioOk() (*bool, bool)`

GetParsesAsRatioOk returns a tuple with the ParsesAsRatio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParsesAsRatio

`func (o *SloV00ReadOnly) SetParsesAsRatio(v bool)`

SetParsesAsRatio sets ParsesAsRatio field to given value.

### HasParsesAsRatio

`func (o *SloV00ReadOnly) HasParsesAsRatio() bool`

HasParsesAsRatio returns a boolean if a field has been set.

### GetProvenance

`func (o *SloV00ReadOnly) GetProvenance() string`

GetProvenance returns the Provenance field if non-nil, zero value otherwise.

### GetProvenanceOk

`func (o *SloV00ReadOnly) GetProvenanceOk() (*string, bool)`

GetProvenanceOk returns a tuple with the Provenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvenance

`func (o *SloV00ReadOnly) SetProvenance(v string)`

SetProvenance sets Provenance field to given value.

### HasProvenance

`func (o *SloV00ReadOnly) HasProvenance() bool`

HasProvenance returns a boolean if a field has been set.

### GetSourceDatasource

`func (o *SloV00ReadOnly) GetSourceDatasource() SloV00DestinationDatasource`

GetSourceDatasource returns the SourceDatasource field if non-nil, zero value otherwise.

### GetSourceDatasourceOk

`func (o *SloV00ReadOnly) GetSourceDatasourceOk() (*SloV00DestinationDatasource, bool)`

GetSourceDatasourceOk returns a tuple with the SourceDatasource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceDatasource

`func (o *SloV00ReadOnly) SetSourceDatasource(v SloV00DestinationDatasource)`

SetSourceDatasource sets SourceDatasource field to given value.

### HasSourceDatasource

`func (o *SloV00ReadOnly) HasSourceDatasource() bool`

HasSourceDatasource returns a boolean if a field has been set.

### GetStatus

`func (o *SloV00ReadOnly) GetStatus() SloV00Status`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SloV00ReadOnly) GetStatusOk() (*SloV00Status, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SloV00ReadOnly) SetStatus(v SloV00Status)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *SloV00ReadOnly) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


