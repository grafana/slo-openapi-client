# SloV00Objective

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **float64** | is a value between 0 and 1 if the value of the query&#39;s output is above the objective, the SLO is met. | 
**Window** | **string** | is a Prometheus-parsable time duration string like 24h, 60m. This is the time window the objective is measured over. | 

## Methods

### NewSloV00Objective

`func NewSloV00Objective(value float64, window string, ) *SloV00Objective`

NewSloV00Objective instantiates a new SloV00Objective object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00ObjectiveWithDefaults

`func NewSloV00ObjectiveWithDefaults() *SloV00Objective`

NewSloV00ObjectiveWithDefaults instantiates a new SloV00Objective object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *SloV00Objective) GetValue() float64`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SloV00Objective) GetValueOk() (*float64, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SloV00Objective) SetValue(v float64)`

SetValue sets Value field to given value.


### GetWindow

`func (o *SloV00Objective) GetWindow() string`

GetWindow returns the Window field if non-nil, zero value otherwise.

### GetWindowOk

`func (o *SloV00Objective) GetWindowOk() (*string, bool)`

GetWindowOk returns a tuple with the Window field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindow

`func (o *SloV00Objective) SetWindow(v string)`

SetWindow sets Window field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


