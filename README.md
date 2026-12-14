# Deploy openGym on Pergola

[Pergola](https://docs.pergola.cloud/docs/overview) is a deployment and runtime platform for web and server applications, a high-availability cluster with auto-scaling, failover handling, fully managed TLS certificates and much more.

[openGym](https://github.com/DuarteSantos8/openGym) is a self-hosted gym and body-weight tracker. You plan weekly routines over a library of more than 5,600 animated exercises, log your workouts with a guided rest timer and follow your progression, records and body weight over time. It is an installable web app with passkey sign-in that syncs between your devices, and your data stays on your own storage.

This template runs the two official openGym images: `web` serves the app and forwards its API calls to `api`, which stores the data.

You can deploy your personal isolated openGym instance on Pergola in a matter of minutes, just follow the steps below.

---
## Deployment Steps

If you do not have a Pergola account yet, signup here: https://console.pergola.cloud

You can use the [CLI](https://get.pergo.la/cli) as described below, or follow the same steps in the [web UI](https://console.pergola.cloud).

### 1. Create your Project

```sh
# Generate a unique project ID
PROJECT_ID="my-opengym-$(openssl rand -hex 2)"

pergola create project $PROJECT_ID \
  --git-url https://github.com/datasophie/opengym-pergola.git \
  --display-name "My openGym"
```

---
### 2. Push Build
Push the build, it will run in the background:
```sh
pergola push build -p $PROJECT_ID
```
This may take a few minutes, but you can proceed with the next steps.

---
### 3. Create a Stage
This will be your personal openGym environment:
```sh
pergola create stage dev -p $PROJECT_ID --type dev
```
You can create as many Stages as you wish.

---
### 4. Push Release once Build is ready
```sh
# Check if your build is ready
pergola list builds -p $PROJECT_ID

# Once ready, push a new release with the latest build
pergola push release -p $PROJECT_ID -s dev -b main_b1

# Get URL of the just deployed openGym
pergola list components -p $PROJECT_ID -s dev
```

---
### 5. Set your URL
Passkeys only work for the exact URL that openGym knows. Bind the URL Pergola has provided above and re-release:
```sh
pergola add config-data default -p $PROJECT_ID -s dev \
  --env ORIGIN=https://<your_opengym_url> \
  --env RP_ID=<your_opengym_url>

pergola push release -p $PROJECT_ID -s dev -c default
```
`ORIGIN` is `https://` and the host, with no path and no trailing `/`. `RP_ID` is the host alone.

Until step 7, everyone who reaches your URL can create a profile, so continue right away.

---
### 6. Create your admin profile
Open your URL and create your profile with a passkey. The first profile on a new instance becomes its owner and admin.

---
### 7. Close the sign-up
Allow new profiles only with an invite code from your admin dashboard, and hide the option to use openGym without an account:
```sh
pergola add config-data default -p $PROJECT_ID -s dev \
  --env INVITE_ONLY=1 \
  --env ALLOW_GUEST=0

pergola push release -p $PROJECT_ID -s dev -c default
```

Once `curl https://<your_opengym_url>/api/config` shows `"invite_only":true`, check that you are the only one:
```sh
curl https://<your_opengym_url>/api/health
```
The answer must show `"users":1`, and your **Settings** must show the **Admin dashboard** under **Account**. If you are the admin but there are more profiles, remove the others in the **Admin dashboard**. If you are not the admin, someone else was faster and now owns this Stage. Delete it and repeat steps 3 to 7 with a new Stage name, for example `prod`, in place of `dev`:
```sh
pergola delete stage dev -p $PROJECT_ID
```

🚀 **That's it! Your openGym is live at the URL Pergola has provided above.**

On your phone, open the URL in the browser and add it to your home screen.

---
## Operate

You can open a shell in your environment:
```sh
pergola exec api -p $PROJECT_ID -s dev -- sh
```

or follow the logs:
```sh
pergola logs component api -p $PROJECT_ID -s dev --follow
```

**Any command you run is executed seamlessly *inside* the Stage, not on your local machine.**

---

### Configuration options

The [pergola.yaml](pergola.yaml) maps one persistent storage, so a restart does not delete your data:

| Component | Path | Content |
|---|---|---|
| `api` | `/data` | Profiles, passkeys, workouts, uploaded photos and videos, the generated session secret and push keys |

`web` has no persistent storage. The exercise animations are part of its image.

You can manage the following configuration data on Pergola:

| Key | Description | Default |
|---|---|---|
| `ORIGIN` | Public URL of openGym, `https://` and the host. Passkeys and the session cookie depend on it | `http://localhost:8080` |
| `RP_ID` | Host of that URL. Changing it later invalidates every passkey | `localhost` |
| `INVITE_ONLY` | `1` allows new profiles only with an invite code | `0` |
| `ALLOW_GUEST` | `0` hides the option to use openGym without an account, which keeps the data in the browser only | `1` |

Re-release (with same Build) after changing any of the configuration data keys above. See [Pergola Stage Configuration](https://docs.pergola.cloud/docs/reference/configurations) for further details.

The [pergola.yaml](pergola.yaml) sets `FIRST_USER_ADMIN=1`, which only applies while no profile exists. You can add further [openGym environment variables](https://github.com/DuarteSantos8/openGym/blob/main/docs/SELF_HOSTING.md), for example `PASSWORD_LOGIN` or the sign-in with your own identity provider, to the `env` of `api` in the [pergola.yaml](pergola.yaml) of your fork. Add secrets such as `OIDC_CLIENT_SECRET` with a `config-ref` and bind them with `pergola add config-data`, so they stay out of your fork.

The image of `web` expects Docker's DNS. A small start script in the [pergola.yaml](pergola.yaml) points it to the DNS of the Stage before nginx starts, so `web` finds `api` after every restart.

Run a single instance only, because openGym keeps its data in files on one storage, so a second instance would be a second writer.

---
## Customisation

The container filesystems are ephemeral - every restart wipes manual changes outside `/data`. To upgrade or customise openGym, fork this repository, change the pinned image tags in [pergola.yaml](pergola.yaml) and point your [Pergola Project](https://docs.pergola.cloud/docs/reference/projects) to your new repository. Always move both images to the same openGym release, and create a backup before upgrading.

openGym is licensed under the [GNU AGPL v3.0](https://github.com/DuarteSantos8/openGym/blob/main/LICENSE). The exercise stills and animations in the `web` image are licensed for use within openGym only and are not covered by the AGPL, see [NOTICE.md](https://github.com/DuarteSantos8/openGym/blob/main/NOTICE.md). This template deploys the unmodified official images and does not change the app, its media or its branding. The openGym project does not make or endorse it.

## Contributing

Pull requests are always welcome! Thank you.
