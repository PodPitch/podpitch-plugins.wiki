# Find podcasts in Claude without a PodPitch account

Public podcast discovery is free from PodPitch. You do not need to create a PodPitch account or connect a PodPitch subscription. You still need to be signed into Claude.

## Set up public discovery

1. In Claude, open **Customize > Plugins**, find **PodPitch**, and add the official plugin. [Find the plugin](https://claude.ai/customize/plugins?q=PodPitch).
2. Open the installed PodPitch plugin and select its **Connectors** tab.
3. Find **podpitch-discovery** and choose **Add**, or **Add for your team** if that is the option shown. In a team workspace, an administrator may need to complete this step.
4. Keep **No sign-in** selected. The public connector address is `https://api.podpitch.com/v1/discovery/mcp/claude`. It does not need headers, an API key, or PodPitch login details.
5. Add the connector, then click **Connect**. Check that **podpitch-discovery** says **Connected**.

The separate connector named **podpitch** is for existing customer accounts. You can leave it unconnected when you only want public discovery.

## Try it

Start a new Claude Chat or Cowork task and ask:

> Find three entrepreneurship podcasts with PodPitch.

When Claude asks to use **Find podcasts** from **podpitch-discovery**, allow the public search. Then ask:

> Get the public PodPitch details for one of those podcasts, including its latest listed episode and listening links.

Allow **Read podcast details** if Claude asks. Results can include the show name, description, host, listening links and latest catalog episode. Missing audience estimates or guest availability should remain unknown. Public results do not include contact email addresses.

## If Claude cannot find the tools

Return to the installed plugin's **Connectors** tab and check that **podpitch-discovery** is **Connected**, then start a new conversation. Installing the plugin and connecting its public server are separate steps in Claude apps. If you only want public discovery and see a PodPitch account login page, return to the connector list and check that you selected **podpitch-discovery**.

## Claude plans and optional account tools

These steps were verified on October 21, 2026 with the official public PodPitch 1.0.1 plugin in a Claude Team workspace, using both ordinary Chat and Cowork. Cowork requires a paid Claude plan. Anthropic documents one custom connector on the Free plan, but this guide's installation test used Team. See [Anthropic's connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) and [Cowork availability](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) for current plan details.

Existing PodPitch customers can separately connect **podpitch** for their campaigns, drafts and inbox. That account connection is optional for public podcast discovery.

Need help? Email [neal@podpitch.com](mailto:neal@podpitch.com).
