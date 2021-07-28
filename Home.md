Welcome to the journal-app wiki!

## Custom CSS

Hi ,

It looks like there could be a styling conflict between the site theme and the forms. To fix this, please try the following custom CSS snippet:

And in case it helps, here's a tutorial on `<a href="https://wpforms.com/developers/how-to-add-custom-css-styles-for-wpforms/" rel="noopener" target="_blank">how to add custom CSS like this to your site</a>`.

Hope this helps!

## Email delivery issue

Hi ,

I'm sorry to hear that you're having issues with email delivery. 

To troubleshoot the issue, you can check that your form notification settings are configured correctly by following our `<a href="https://wpforms.com/docs/setup-form-notification-wpforms/" rel="noopener" target="_blank">tutorial</a>`.

If your notification settings are correct, the issue is likely because the emails sent from WordPress are not authenticated (unlike emails sent directly from dedicated email service providers). As a result, they are likely to be filtered by the receiving mail server.

To resolve email delivery issues like this, you can configure a SMTP plugin on your site so that emails are sent as authenticated. We have an article with a list of `<a href="https://wpforms.com/docs/how-to-fix-wordpress-contact-form-not-sending-email-with-smtp/" rel="noopener" target="_blank">`recommended SMTP options`</a>` and links to their setup tutorials.

I hope this helps :)
