<img src="https://raw.githubusercontent.com/axuno/MailMergeLib/master/MailMergeLlib.png" width="300" alt="Logo">

# Welcome to the MailMergeLib wiki
MailMergeLib is an SMTP template mail client library written in C# which provides comfortable mail merge capabilities and SMTP fail-over features, as well as replacing ```{placeholders}``` in the text with data.

## Getting started

### Send a single mail message

```csharp
using MailMergeLib;

var variables = new Dictionary<string, object>() { { "Email", "sample@example.com" }, {"Name", "John Specimen"} };

// create a new message with plain text and HTML body parts
// Placeholders are the variable names in curly braces
var mmm = new MailMergeMessage("Personal message for {Name}", "This is pure text for {Name}",
			"<html><head><title>No title</title></head><body>This is HTML text for {Name}</body></html>");

mmm.MailMergeAddresses.Add(new MailMergeAddress(MailAddressType.From, "whatever@example.com"));
mmm.MailMergeAddresses.Add(new MailMergeAddress(MailAddressType.To, "{Name}", "{Email}"));

// you want to see how the final message will look like? Just save it to a file and explore:
// mmm.GetMimeMessage(variables).WriteTo("enter-your-filename-here.eml");

var mms = new MailMergeSender();

mms.Config.MaxNumOfSmtpClients = 1;  // enough for a single email
mms.Config.SmtpClientConfig[0].MessageOutput = MessageOutput.SmtpServer;
mms.Config.SmtpClientConfig[0].ClientDomain = "mail.sample.com";
mms.Config.SmtpClientConfig[0].SmtpHost = "smtp.mailprovider.net";
mms.Config.SmtpClientConfig[0].SmtpPort = 587;
mms.Config.SmtpClientConfig[0].NetworkCredential = new Credential("username", "password");
mms.Config.SmtpClientConfig[0].MaxFailures = 3;

mms.Send(mmm, (object) variables);
```
### Send a mail message to a list of recipients

Simply replace the variables part from the sample above with this:
```csharp
var variables = new[]
{
	new {
		Email = "sample@example.com",
		Name = "John Specimen",
	},
	new {
		Email = "mary@example.com",
		Name = "Mary Specimen",
	}
};
```
Then use the ```IEnumerable``` overload of the send method:
```csharp
mms.Send(mmm, variables);
```
