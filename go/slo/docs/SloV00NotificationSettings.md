# SloV00NotificationSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ContactPoint** | Pointer to **string** | The contact point that notifications for this burn rate alert are sent to. Mutually exclusive with \&quot;policy\&quot;. | [optional] 
**Policy** | Pointer to **string** | The name of the notification policy to route notifications that match this burn rate alert through. Mutually exclusive with \&quot;contactPoint\&quot;. If both contactPoint and policy are unset, the default notification policy is used. | [optional] 

## Methods

### NewSloV00NotificationSettings

`func NewSloV00NotificationSettings() *SloV00NotificationSettings`

NewSloV00NotificationSettings instantiates a new SloV00NotificationSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00NotificationSettingsWithDefaults

`func NewSloV00NotificationSettingsWithDefaults() *SloV00NotificationSettings`

NewSloV00NotificationSettingsWithDefaults instantiates a new SloV00NotificationSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContactPoint

`func (o *SloV00NotificationSettings) GetContactPoint() string`

GetContactPoint returns the ContactPoint field if non-nil, zero value otherwise.

### GetContactPointOk

`func (o *SloV00NotificationSettings) GetContactPointOk() (*string, bool)`

GetContactPointOk returns a tuple with the ContactPoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactPoint

`func (o *SloV00NotificationSettings) SetContactPoint(v string)`

SetContactPoint sets ContactPoint field to given value.

### HasContactPoint

`func (o *SloV00NotificationSettings) HasContactPoint() bool`

HasContactPoint returns a boolean if a field has been set.

### GetPolicy

`func (o *SloV00NotificationSettings) GetPolicy() string`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *SloV00NotificationSettings) GetPolicyOk() (*string, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *SloV00NotificationSettings) SetPolicy(v string)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *SloV00NotificationSettings) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


