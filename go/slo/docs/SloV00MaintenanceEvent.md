# SloV00MaintenanceEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndTimeIso8601** | Pointer to **string** | End of the maintenance window, RFC 3339 / ISO 8601. Absent for open-ended windows. | [optional] 
**Name** | **string** | Name of the MaintenanceEvent resource that targets this SLO. | 
**StartTimeIso8601** | **string** | Start of the maintenance window, RFC 3339 / ISO 8601. | 

## Methods

### NewSloV00MaintenanceEvent

`func NewSloV00MaintenanceEvent(name string, startTimeIso8601 string, ) *SloV00MaintenanceEvent`

NewSloV00MaintenanceEvent instantiates a new SloV00MaintenanceEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00MaintenanceEventWithDefaults

`func NewSloV00MaintenanceEventWithDefaults() *SloV00MaintenanceEvent`

NewSloV00MaintenanceEventWithDefaults instantiates a new SloV00MaintenanceEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndTimeIso8601

`func (o *SloV00MaintenanceEvent) GetEndTimeIso8601() string`

GetEndTimeIso8601 returns the EndTimeIso8601 field if non-nil, zero value otherwise.

### GetEndTimeIso8601Ok

`func (o *SloV00MaintenanceEvent) GetEndTimeIso8601Ok() (*string, bool)`

GetEndTimeIso8601Ok returns a tuple with the EndTimeIso8601 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTimeIso8601

`func (o *SloV00MaintenanceEvent) SetEndTimeIso8601(v string)`

SetEndTimeIso8601 sets EndTimeIso8601 field to given value.

### HasEndTimeIso8601

`func (o *SloV00MaintenanceEvent) HasEndTimeIso8601() bool`

HasEndTimeIso8601 returns a boolean if a field has been set.

### GetName

`func (o *SloV00MaintenanceEvent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SloV00MaintenanceEvent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SloV00MaintenanceEvent) SetName(v string)`

SetName sets Name field to given value.


### GetStartTimeIso8601

`func (o *SloV00MaintenanceEvent) GetStartTimeIso8601() string`

GetStartTimeIso8601 returns the StartTimeIso8601 field if non-nil, zero value otherwise.

### GetStartTimeIso8601Ok

`func (o *SloV00MaintenanceEvent) GetStartTimeIso8601Ok() (*string, bool)`

GetStartTimeIso8601Ok returns a tuple with the StartTimeIso8601 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTimeIso8601

`func (o *SloV00MaintenanceEvent) SetStartTimeIso8601(v string)`

SetStartTimeIso8601 sets StartTimeIso8601 field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


