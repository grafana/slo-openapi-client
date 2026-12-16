# SloV00AdvancedOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MinFailures** | Pointer to **int64** | The number of failures required before an alert will trigger. This can be used to reduce noisiness in alerting for lower-traffic systems. For Ratio queries, the failure count is totalMetric - successMetric For Freeform queries that can be parsed as a ratio of counters, the failure count is denominator - numerator Setting 0 and leaving this unset have the same effect. | [optional] 

## Methods

### NewSloV00AdvancedOptions

`func NewSloV00AdvancedOptions() *SloV00AdvancedOptions`

NewSloV00AdvancedOptions instantiates a new SloV00AdvancedOptions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00AdvancedOptionsWithDefaults

`func NewSloV00AdvancedOptionsWithDefaults() *SloV00AdvancedOptions`

NewSloV00AdvancedOptionsWithDefaults instantiates a new SloV00AdvancedOptions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMinFailures

`func (o *SloV00AdvancedOptions) GetMinFailures() int64`

GetMinFailures returns the MinFailures field if non-nil, zero value otherwise.

### GetMinFailuresOk

`func (o *SloV00AdvancedOptions) GetMinFailuresOk() (*int64, bool)`

GetMinFailuresOk returns a tuple with the MinFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinFailures

`func (o *SloV00AdvancedOptions) SetMinFailures(v int64)`

SetMinFailures sets MinFailures field to given value.

### HasMinFailures

`func (o *SloV00AdvancedOptions) HasMinFailures() bool`

HasMinFailures returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


