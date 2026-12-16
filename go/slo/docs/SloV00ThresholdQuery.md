# SloV00ThresholdQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GroupByLabels** | Pointer to **[]string** |  | [optional] 
**SourceDatasourceUid** | Pointer to **string** | datasourceUid the SLI query runs against, when unset fallback to &#x60;spec.destinationDatasource.uid&#x60; | [optional] 
**Threshold** | [**SloV00Threshold**](SloV00Threshold.md) |  | 
**ThresholdExpression** | **string** |  | 

## Methods

### NewSloV00ThresholdQuery

`func NewSloV00ThresholdQuery(threshold SloV00Threshold, thresholdExpression string, ) *SloV00ThresholdQuery`

NewSloV00ThresholdQuery instantiates a new SloV00ThresholdQuery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00ThresholdQueryWithDefaults

`func NewSloV00ThresholdQueryWithDefaults() *SloV00ThresholdQuery`

NewSloV00ThresholdQueryWithDefaults instantiates a new SloV00ThresholdQuery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGroupByLabels

`func (o *SloV00ThresholdQuery) GetGroupByLabels() []string`

GetGroupByLabels returns the GroupByLabels field if non-nil, zero value otherwise.

### GetGroupByLabelsOk

`func (o *SloV00ThresholdQuery) GetGroupByLabelsOk() (*[]string, bool)`

GetGroupByLabelsOk returns a tuple with the GroupByLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupByLabels

`func (o *SloV00ThresholdQuery) SetGroupByLabels(v []string)`

SetGroupByLabels sets GroupByLabels field to given value.

### HasGroupByLabels

`func (o *SloV00ThresholdQuery) HasGroupByLabels() bool`

HasGroupByLabels returns a boolean if a field has been set.

### GetSourceDatasourceUid

`func (o *SloV00ThresholdQuery) GetSourceDatasourceUid() string`

GetSourceDatasourceUid returns the SourceDatasourceUid field if non-nil, zero value otherwise.

### GetSourceDatasourceUidOk

`func (o *SloV00ThresholdQuery) GetSourceDatasourceUidOk() (*string, bool)`

GetSourceDatasourceUidOk returns a tuple with the SourceDatasourceUid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceDatasourceUid

`func (o *SloV00ThresholdQuery) SetSourceDatasourceUid(v string)`

SetSourceDatasourceUid sets SourceDatasourceUid field to given value.

### HasSourceDatasourceUid

`func (o *SloV00ThresholdQuery) HasSourceDatasourceUid() bool`

HasSourceDatasourceUid returns a boolean if a field has been set.

### GetThreshold

`func (o *SloV00ThresholdQuery) GetThreshold() SloV00Threshold`

GetThreshold returns the Threshold field if non-nil, zero value otherwise.

### GetThresholdOk

`func (o *SloV00ThresholdQuery) GetThresholdOk() (*SloV00Threshold, bool)`

GetThresholdOk returns a tuple with the Threshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreshold

`func (o *SloV00ThresholdQuery) SetThreshold(v SloV00Threshold)`

SetThreshold sets Threshold field to given value.


### GetThresholdExpression

`func (o *SloV00ThresholdQuery) GetThresholdExpression() string`

GetThresholdExpression returns the ThresholdExpression field if non-nil, zero value otherwise.

### GetThresholdExpressionOk

`func (o *SloV00ThresholdQuery) GetThresholdExpressionOk() (*string, bool)`

GetThresholdExpressionOk returns a tuple with the ThresholdExpression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThresholdExpression

`func (o *SloV00ThresholdQuery) SetThresholdExpression(v string)`

SetThresholdExpression sets ThresholdExpression field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


