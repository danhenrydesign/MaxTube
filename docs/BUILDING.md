# Building the app on the self-hosted runner

The workflows in this repo run on a self-hosted runner (`maxtube-mac`, installed in `~/actions-runner` on the Mac). It does **not** start with the system: start it before triggering a workflow and stop it when the build is done.

These steps cover the **Create YouTube Plus or MaxTube app** workflow.

## 1. Update the IPA link

The workflow reads the IPA link from the `IPA_URL` repository secret, so the link stays out of the public build logs. Update it whenever you want to build from a different IPA.

1. Upload the decrypted IPA and copy a **direct download** link. For Dropbox, change `dl=0` at the end of the link to `dl=1`.
2. Save the link, pasting it when prompted:

   ```sh
   gh secret set IPA_URL -R danhenrydesign/MaxTube
   ```

   Or on GitHub: **Settings** > **Secrets and variables** > **Actions**, then add or edit `IPA_URL`.

GitHub never shows a saved secret again. To see when it was last updated, run `gh secret list -R danhenrydesign/MaxTube`.

## 2. Start the runner

In a Terminal window:

```sh
cd ~/actions-runner && ./run.sh
```

Wait for `Listening for Jobs`. Leave the window open and keep the Mac awake until the build finishes.

## 3. Trigger the build

1. Open [**Actions** > **Create YouTube Plus or MaxTube app**](https://github.com/danhenrydesign/MaxTube/actions/workflows/main.yml).
2. Click **Run workflow**, choose the tweaks and the YTPlus version, then click **Run workflow** again.

Or from a second Terminal window, for example:

```sh
gh workflow run main.yml -R danhenrydesign/MaxTube \
  -f tweak_version=6.0 -f enable_youpip=true -f enable_yq=true -f enable_demc=true
```

If the job stays queued, the runner isn't running: go back to step 2.

## 4. Get the IPA

Wait until **both** jobs, *Build Tweaks* and *Package IPA*, succeed. The runner window shows each one as `completed with result: Succeeded`.

The IPA is attached to a new **draft** release on the [releases page](https://github.com/danhenrydesign/MaxTube/releases).

If a job fails, open it on the Actions page to see the error. Leave the runner on while you fix the problem and run the workflow again.

## 5. Stop the runner

Press **Ctrl-C** in the runner's Terminal window. Do this only after both jobs finish, because stopping it earlier cancels the build.

To confirm it's `offline`:

```sh
gh api repos/danhenrydesign/MaxTube/actions/runners --jq '.runners[] | "\(.name): \(.status)"'
```

If you no longer need the IPA link, disable it at your file provider.

## Other workflows

The other workflows also need the runner, so follow steps 2 and 5 for them too. **[BETA] Create YouTube Plus app** still takes its IPA and tweak links as form inputs, and those links are visible in the public build logs.
