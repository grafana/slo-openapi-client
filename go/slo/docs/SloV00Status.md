# SloV00Status

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** | Only present if type &#x3D;&#x3D; \&quot;error\&quot; | [optional] 
**Type** | **string** |  | 

## Methods

### NewSloV00Status

`func NewSloV00Status(type_ string, ) *SloV00Status`

NewSloV00Status instantiates a new SloV00Status object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00StatusWithDefaults

`func NewSloV00StatusWithDefaults() *SloV00Status`

NewSloV00StatusWithDefaults instantiates a new SloV00Status object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *SloV00Status) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *SloV00Status) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *SloV00Status) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *SloV00Status) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetType

`func (o *SloV00Status) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SloV00Status) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SloV00Status) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


