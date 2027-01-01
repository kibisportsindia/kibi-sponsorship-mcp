# ChatGPT plugin package (draft)

This folder is the package for OpenAI's plugin directory, which serves ChatGPT and Codex. It points at the hosted server `https://mcp.kibisports.com/mcp` and adds listing text, an icon, a short onboarding skill and the review test cases.

Nothing here is submitted yet. Steps, from OpenAI's submission guide (read 1-Jan-2027):

1. Verify the business in the OpenAI organisation settings.
2. Zip the contents of this folder (`plugin.json` at the ZIP root) and upload it under Plugins.
3. Connect the server. The portal shows a domain-verification token, which must be served as plain text at `https://mcp.kibisports.com/.well-known/openai-apps-challenge`.
4. Add reviewer sign-in details in the portal. OpenAI asks for a test account that works without an emailed code, so the reviewer needs a KIBI access key to paste on the sign-in page.
5. Run all eight test cases with that test account, record a short walkthrough video, and add its link as `demo_recording_url` under `review` in `plugin.json`.
6. Pick the category the dashboard offers that fits best and set `category` to it.

Open points before upload:

- Test cases 4 and 5 assume the preview-and-confirm step and the "my requests" tool are switched on for the live server.
- `countries` is set to India only.
