The **major** changes are the following:
* Instead of using ```System.Net.Mail``` in version 4,  version 5 uses ```MailKit``` and ```MimeKit```.
* Instead of ```TextVariableManager``` the ```SmartFormat.Net``` library is used
* Instead of ```HtmlAgilityPack``` now ```Anglesharp``` is used

In order to migrate to version 5.0.0 the easiest way is:
* Remove any references to ```MailMergeLib``` version 4 and ```System.Net.Mail```
* Add a reference to ```MailMergeLib``` version 5, ```MailKit``` and ```MimeKit```
* You will get a bunch of compiler errors. Resolve them using the following table to find the counterparts for class properties and methods in version 5.

Together with the examples in the Wiki or the UnitTests you will be able to fix any remaining code issues.
This migration guide refers to versions 4.0.3 and 5.0.0.

## MailMergeSender

| *MailMergeSender v4* | *MailMergeSender v5.0.0* |
| --- | --- |
| using MailMergeLib;<br/>using System.Net.Mail; | using MailMergeLib;<br/>using MailKit;<br/>using MimeKit; |
| SendAllAsync(MailMergeMessage mailMergeMessage) | Task SendAsync&lt;T&gt;(MailMergeMessage mailMergeMessage, IEnumerable&lt;T&gt; dataSource) |
| SendAsync(MailMergeMessage mailMergeMessage) | Task SendAsync(MailMergeMessage mailMergeMessage, object dataItem) |
| SendAll(MailMergeMessage mailMergeMessage) | Send&lt;T&gt;(MailMergeMessage mailMergeMessage, IEnumerable&lt;T&gt; dataSource)  |
| Send(MailMergeMessage mailMergeMessage) | Send(MailMergeMessage mailMergeMessage, object dataItem) |
| SendCancel() | SendCancel(int waitTime = 0); |
| OnBeforeSend | OnBeforeSend |
| OnAfterSend | OnAfterSend |
| OnSendFailure | OnSendFailure |
| OnMergeBegin | OnMergeBegin |
| OnMergeProgress | OnMergeProgress |
| OnMergeComplete | OnMergeComplete |
| Dispose() | Dispose() |
| n/a | EventHandler&lt;MailMessageFailureEventArgs&gt; OnMessageFailure |
| n/a | IsBusy |
| ReadySent | n/a – use IsBusy |
| ReadyMerged | n/a – use IsBusy |
| **>>>>>>>>>>>>>>>** | **SenderConfig /** |
| n/a | MaxNumOfSmtpClients |
| n/a | SmtpClientConfig[] SmtpClientConfig |
| **>>>>>>>>>>>>>>>** |**SenderConfig / SmtpClientContig /**|
| n/a | ReadSmtpConfigurationFromWebConfig() |
| SmtpHost | SmtpHost |
| SmtpPort | SmtpPort |
| LocalHostName | ClientDomain |
| MailOutputDirectory | MailOutputDirectory |
| MessageOutput | MessageOutput |
| EnableSsl | SecureSocketOptions SecureSocketOptions |
| UseDefaultCredentials | Credential NetworkCredential is used when set and the SMTP server requires it |
| n/a | IPEndPoint LocalEndPoint |
| n/a | RemoteCertificateValidationCallback ServerCertificateValidationCallback |
| Timeout | Timeout |
| MaxFailures | MaxFailures |
| RetryDelayTime | RetryDelayTime |
| DelayBetweenMessages | DelayBetweenMessages |
| SetSmtpAuthentification() | Credential NetworkCredential |
| n/a – SMTP Logging | IProtocolLogger GetProtocolLogger() |
| n/a – SMTP Logging | LogOutputDirectory |
| n/a – SMTP Logging | EnableLogOutput |


## MailMergeSender

| *MailMergeMessage v4* | *MailMergeMessage v5.0.0* |
| --- | --- |
| using MailMergeLib;<br/>using System.Net.Mail; | using MailMergeLib;<br/>using MailKit;<br/>using MimeKit; ||
| Subject | Subject |
| PlainText | PlainText |
| HtmlText | HtmlText |
| DataSource | n/a – no more BindingSource from System.Windows.Forms |
| DataMember | n/a – no more BindingSource from System.Windows.Forms |
| CurrentDataItem | n/a – no more BindingSource from System.Windows.Forms |
| DataItemCount | n/a – no more BindingSource from System.Windows.Forms |
| CurrentDataPosition | n/a – no more BindingSource from System.Windows.Forms |
| OnDataChanged | n/a – no more BindingSource from System.Windows.Forms |
| GetBindingSource() | n/a – no more BindingSource from System.Windows.Forms |
| FileAttachments | FileAttachments |
| StreamAttachments | StreamAttachments |
| InlineAttachments | InlineAttachments |
| StringAttachments | StringAttachments |
| MailMergeAddresses | MailMergeAddresses |
| Headers | HeaderList Headers |
| DeliveryNotificationOptions | n/a |
| Dispose() | Dispose() |
| // using HtmlAgilityPack;<br/>ConvertHtmlToPlainText(IHtmlConverter converter) | // using AngleSharp;<br/>ConvertHtmlToPlainText(IHtmlConverter converter) |
| GetTextVariableManager() | MailSmartFormatter SmartFormatter |
| SetVariables(Dictionary&lt;string, string&gt; vars) | n/a |
| MailMessageGetMailMessage() | MimeMessage GetMimeMessage(object dataItem = default(object)) |
| AddExternalInlineAttachment(FileAttachment att) | AddExternalInlineAttachment(FileAttachment att) |
| ClearExternalInlineAttachment() | ClearExternalInlineAttachment() |
| **>>>>>>>>>>>>>>>** | **MessageConfig /** |
| TextTransferEncoding | ContentEncoding TextTransferEncoding |
| BinaryTransferEncoding | ContentEncoding BinaryTransferEncoding |
| CharacterEncoding | CharacterEncoding |
| CultureInfo | CultureInfo |
| FileBaseDir | FileBaseDirectory |
| IgnoreEmptyRecipientAddr | IgnoreIllegalRecipientAddresses |
| Priority | MessagePriority Priority |
| n/a | MailboxAddress StandardFromAddress |
| n/a | Organization |
| Xmailer | Xmailer |
| n/a | MessageConfig / SmartFormatterConfig |
| n/a | ParseErrorAction |
| n/a | FormatErrorAction |


## MailMergeAddress

| *MailMergeAddress v4* | *MailMergeAddress v5.0.0* |
| --- | --- |
| using MailMergeLib;<br/>using System.Net.Mail; | using MailMergeLib;<br/>using MailKit;<br/>using MimeKit; ||
| var mmm = new MailMergeMessage();  mmm.MailMergeAddresses.Add(newMailMergeAddress(MailAddressType.To, &quot; email@address.com&quot;, &quot; name &quot;)); | var mmm = new MailMergeMessage();<br/>**// sequence of name and email changed, following**<br/>**// common convention**<br/>mmm.MailMergeAddresses.Add(newMailMergeAddress(MailAddressType.To, &quot;name&quot;, &quot;email@address.com&quot;)); |