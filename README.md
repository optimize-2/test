# Outlook Auto Register (GitHub Actions Edition)

This is a modified version of the original Outlook Register script, specifically designed and optimized to run as a **GitHub Action**. It runs directly on GitHub's infrastructure without requiring local proxy pools, GUI desktop environments, or complex setups.

## Features Added/Modified

1. **GitHub Actions Support**: Built-in `.github/workflows/run-autoregister.yml` designed for automated workflow running.
2. **Headless Mode by Default**: Adapted `playwright` and `patchright` controllers to run in pure headless mode (`headless=True`), bypassing the need to start an X11 virtual screen or `xvfb`.
3. **No Local Proxy Needed**: In GitHub Actions, traffic goes directly through GitHub's servers, eliminating the need for complex proxy configurations (`proxy=""`). Microsoft restrictions apply, but this handles pure server execution directly.
4. **Parameter Injection**: Safely injects `concurrent_flows` and `max_tasks` from the GitHub Actions dispatch event right into `config.json` sequentially.
5. **Auto Artifact Upload**: Registered accounts (`logged_email.txt` etc.) and tokens are automatically packaged into `Outlook-Results.zip` upon completion.

## How to use

1. Go to the **Actions** tab of this repository.
2. Select **"Outlook Auto Register"** from the left workflows list.
3. Click the **"Run workflow"** button on the right side.
4. Input your desired `concurrent_flows` (e.g. `1` or `2`) and `max_tasks` (total accounts to register).
5. Click **Run workflow** to start.
6. Once the execution is completed, go to the action summary page to download the generated `.zip` artifact under the **Artifacts** section at the bottom.

## Warning
- Running aggressive automations from cloud IPs might restrict account lifetimes or result in immediate registration failures based on Microsoft's strict IP bans. This purely serves testing or specific IP scenarios and does not guarantee a 100% success rate on datacenter IPs without a proxy.
