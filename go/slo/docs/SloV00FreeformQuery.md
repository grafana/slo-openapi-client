# SloV00FreeformQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** |  | 
**SourceDatasourceUid** | Pointer to **string** | datasourceUid the SLI query runs against, when unset fallback to &#x60;spec.destinationDatasource.uid&#x60; | [optional] 

## Methods

### NewSloV00FreeformQuery

`func NewSloV00FreeformQuery(query string, ) *SloV00FreeformQuery`

NewSloV00FreeformQuery instantiates a new SloV00FreeformQuery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00FreeformQueryWithDefaults

`func NewSloV00FreeformQueryWithDefaults() *SloV00FreeformQuery`

NewSloV00FreeformQueryWithDefaults instantiates a new SloV00FreeformQuery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *SloV00FreeformQuery) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *SloV00FreeformQuery) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *SloV00FreeformQuery) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetSourceDatasourceUid

`func (o *SloV00FreeformQuery) GetSourceDatasourceUid() string`

GetSourceDatasourceUid returns the SourceDatasourceUid field if non-nil, zero value otherwise.

### GetSourceDatasourceUidOk

`func (o *SloV00FreeformQuery) GetSourceDatasourceUidOk() (*string, bool)`

GetSourceDatasourceUidOk returns a tuple with the SourceDatasourceUid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceDatasourceUid

`func (o *SloV00FreeformQuery) SetSourceDatasourceUid(v string)`

SetSourceDatasourceUid sets SourceDatasourceUid field to given value.

### HasSourceDatasourceUid

`func (o *SloV00FreeformQuery) HasSourceDatasourceUid() bool`

HasSourceDatasourceUid returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


