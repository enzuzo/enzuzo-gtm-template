## Enzuzo GTM Template

This is the GTM template for the [Enzuzo cookie manager.](enzuzo.com). 

### Installation

In the "Cookie Consent" section of Enzuzo, click on "Add To Website". Then, a text box will appear with the following text:

```
<script src="<some url here>"></script>
```

Copy the URL into the "Enzuzo Script URL" field in the template, and then use it as normal.
### Loading order

For the saved choice to reach Google's first request, load the Enzuzo cookie banner before GTM:

1. Add the banner `<script>` (without `async` or `defer`) in `<head>`, above the GTM snippet.
2. In the template, tick "Advanced > Do not automatically inject script".
3. Leave "Regional Consent Defaults" empty.

The banner then sends Google's consent default and updates itself, as gtag commands in `dataLayer`, from your Enzuzo region settings. Where Google Consent Mode is off for the visitor's region, it sends none. The template sets no defaults at all in this setup: its default consent fields and the regional table only apply when GTM loads before the banner. It still sets the developer ID and URL passthrough, and turns on ads data redaction when that box is ticked. Leaving the box unticked doesn't turn off the redaction the banner sets. If automatic Google consent updates are off in Enzuzo, the template uses the banner's consent state as its default instead, and still skips the regional table.

When GTM loads first, including when the template injects the banner itself, the template applies its default consent fields and regional rows. It then reads the banner's saved category cookies and denies any category a returning visitor declined, so a granted default or regional row can't run ahead of that choice while the banner loads. Saved acceptances wait for the banner, which may hold a newer choice.

Keep automatic Google consent updates on in Enzuzo if your tags wait for `enzuzo_gcm_tag_ready` or `enzuzoGcmTag.ready`. With updates off, the banner never sends that signal, so those tags don't run even after a visitor accepts. Basic Google Consent Mode needs this too.

The template only supports GTM's standard `dataLayer`. If your GTM snippet uses a renamed data layer, the banner's consent signals don't reach the container, so don't use version 3 there.
