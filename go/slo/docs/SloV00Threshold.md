# SloV00Threshold

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Operator** | **string** | Operator to define the threshold condition for the SLO. Example usage: - For success thresholds: use \&quot;&lt; 1.5\&quot; to ensure response times remain below 1.5 seconds. - For failure thresholds: use \&quot;&gt; 80%\&quot; to alert when memory usage exceeds 80%. | 
**Value** | **float64** | the threshold to compare the calculated expression against | 

## Methods

### NewSloV00Threshold

`func NewSloV00Threshold(operator string, value float64, ) *SloV00Threshold`

NewSloV00Threshold instantiates a new SloV00Threshold object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00ThresholdWithDefaults

`func NewSloV00ThresholdWithDefaults() *SloV00Threshold`

NewSloV00ThresholdWithDefaults instantiates a new SloV00Threshold object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOperator

`func (o *SloV00Threshold) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *SloV00Threshold) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *SloV00Threshold) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetValue

`func (o *SloV00Threshold) GetValue() float64`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SloV00Threshold) GetValueOk() (*float64, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SloV00Threshold) SetValue(v float64)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


