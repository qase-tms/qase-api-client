# ReviewCommentUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **string** | Comment text in Markdown. Omit to leave the content unchanged. | [optional]
**attachments** | **string[]** | Hashes of files uploaded earlier to the same project with the attachment API (see &#x60;POST /attachment/{code}&#x60;). When provided, replaces the current attachment list; an empty array removes all attachments. Omit to leave attachments unchanged. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
