# Just-in-Time Production Access

An interactive, narrated explainer about replacing permanent privileged production access with time-bound, just-in-time role activation.

The narrated introduction presents a solution built by Srinivasagopalan, Cyber Security Engineer - Senior Consultant, while working at a previous organization.

The production-console scenes are illustrative: command output, ticket IDs, and durations are sample values, not a product-specific CLI or configuration.

The story starts with GRC raising the permanent-production-access problem and IAM designing the JIT solution. The production engineer joins later for an IAM-led walkthrough; IAM also leads the migration and removal of standing access. Conversations are staged as in-person meetings with illustrated avatars rather than chat messages. Srini is the sole IAM character and is identified as the IAM Lead.

The architecture scene shows SailPoint IdentityIQ as the RBAC control plane: roles can bundle multiple entitlement types, while role intelligence keeps production and non-production access from being combined in a single role.

Pre-approved JIT eligibility is also reviewed periodically through the User Access Re-certification process.

## View it

Open `index.html` in a modern browser and select **Start the walkthrough**. The first scene narrates the project introduction and presenter details. Hover over or select **Architecture** to preview the IdentityIQ design in a popup. Click or tap the walkthrough content to pause or resume; the playback controls remain available as well. The walkthrough is a static page; it needs no server, build step, or dependencies. Speech uses the browser's built-in text-to-speech and can be turned off at any time.

## Publish on GitHub Pages

Create a public repository and upload the contents of this folder to its root. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub Pages will publish the explainer at `https://<your-username>.github.io/<repository-name>/`.

The story uses generic character names and does not identify an employer or customer. The 48% outcome is presented as the project result provided for this explainer.
