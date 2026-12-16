# SloV00DestinationDatasource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | type of the datasource, if not present should default to mimir | [optional] 
**Uid** | Pointer to **string** | UID of the datasource, if not present should default to the plugin&#39;s configured default datasource | [optional] 

## Methods

### NewSloV00DestinationDatasource

`func NewSloV00DestinationDatasource() *SloV00DestinationDatasource`

NewSloV00DestinationDatasource instantiates a new SloV00DestinationDatasource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00DestinationDatasourceWithDefaults

`func NewSloV00DestinationDatasourceWithDefaults() *SloV00DestinationDatasource`

NewSloV00DestinationDatasourceWithDefaults instantiates a new SloV00DestinationDatasource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SloV00DestinationDatasource) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SloV00DestinationDatasource) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SloV00DestinationDatasource) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *SloV00DestinationDatasource) HasType() bool`

HasType returns a boolean if a field has been set.

### GetUid

`func (o *SloV00DestinationDatasource) GetUid() string`

GetUid returns the Uid field if non-nil, zero value otherwise.

### GetUidOk

`func (o *SloV00DestinationDatasource) GetUidOk() (*string, bool)`

GetUidOk returns a tuple with the Uid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUid

`func (o *SloV00DestinationDatasource) SetUid(v string)`

SetUid sets Uid field to given value.

### HasUid

`func (o *SloV00DestinationDatasource) HasUid() bool`

HasUid returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


