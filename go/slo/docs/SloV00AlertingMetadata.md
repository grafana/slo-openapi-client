# SloV00AlertingMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Annotations** | Pointer to [**[]SloV00Label**](SloV00Label.md) |  | [optional] 
**Enrichments** | Pointer to [**[]SloV00AlertEnrichment**](SloV00AlertEnrichment.md) | Enrichments to apply when this burn rate alert fires. | [optional] 
**Labels** | Pointer to [**[]SloV00Label**](SloV00Label.md) |  | [optional] 
**NotificationSettings** | Pointer to [**SloV00NotificationSettings**](SloV00NotificationSettings.md) | Where notifications for this burn rate alert are sent. Only applied when the Grafana instance&#39;s alertingSystem is \&quot;grafana\&quot;. | [optional] 

## Methods

### NewSloV00AlertingMetadata

`func NewSloV00AlertingMetadata() *SloV00AlertingMetadata`

NewSloV00AlertingMetadata instantiates a new SloV00AlertingMetadata object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSloV00AlertingMetadataWithDefaults

`func NewSloV00AlertingMetadataWithDefaults() *SloV00AlertingMetadata`

NewSloV00AlertingMetadataWithDefaults instantiates a new SloV00AlertingMetadata object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAnnotations

`func (o *SloV00AlertingMetadata) GetAnnotations() []SloV00Label`

GetAnnotations returns the Annotations field if non-nil, zero value otherwise.

### GetAnnotationsOk

`func (o *SloV00AlertingMetadata) GetAnnotationsOk() (*[]SloV00Label, bool)`

GetAnnotationsOk returns a tuple with the Annotations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnnotations

`func (o *SloV00AlertingMetadata) SetAnnotations(v []SloV00Label)`

SetAnnotations sets Annotations field to given value.

### HasAnnotations

`func (o *SloV00AlertingMetadata) HasAnnotations() bool`

HasAnnotations returns a boolean if a field has been set.

### GetEnrichments

`func (o *SloV00AlertingMetadata) GetEnrichments() []SloV00AlertEnrichment`

GetEnrichments returns the Enrichments field if non-nil, zero value otherwise.

### GetEnrichmentsOk

`func (o *SloV00AlertingMetadata) GetEnrichmentsOk() (*[]SloV00AlertEnrichment, bool)`

GetEnrichmentsOk returns a tuple with the Enrichments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnrichments

`func (o *SloV00AlertingMetadata) SetEnrichments(v []SloV00AlertEnrichment)`

SetEnrichments sets Enrichments field to given value.

### HasEnrichments

`func (o *SloV00AlertingMetadata) HasEnrichments() bool`

HasEnrichments returns a boolean if a field has been set.

### GetLabels

`func (o *SloV00AlertingMetadata) GetLabels() []SloV00Label`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *SloV00AlertingMetadata) GetLabelsOk() (*[]SloV00Label, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *SloV00AlertingMetadata) SetLabels(v []SloV00Label)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *SloV00AlertingMetadata) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetNotificationSettings

`func (o *SloV00AlertingMetadata) GetNotificationSettings() SloV00NotificationSettings`

GetNotificationSettings returns the NotificationSettings field if non-nil, zero value otherwise.

### GetNotificationSettingsOk

`func (o *SloV00AlertingMetadata) GetNotificationSettingsOk() (*SloV00NotificationSettings, bool)`

GetNotificationSettingsOk returns a tuple with the NotificationSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotificationSettings

`func (o *SloV00AlertingMetadata) SetNotificationSettings(v SloV00NotificationSettings)`

SetNotificationSettings sets NotificationSettings field to given value.

### HasNotificationSettings

`func (o *SloV00AlertingMetadata) HasNotificationSettings() bool`

HasNotificationSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


