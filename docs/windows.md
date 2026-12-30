# Windows

The dashboard and the README editor run on Windows, but there is no background uploader. You keep a terminal window open while you want your site to stay up to date.

These steps are not tested on every release. If one fails, please [open an issue](https://github.com/darrellchee/vibe-check/issues/new/choose).

Use **Command Prompt** for the commands below. PowerShell can block `npm`.

You need [Node.js 24](https://nodejs.org/en/download) and [git](https://git-scm.com/downloads).

1. Deploy your site with the button in the [README](../README.md#set-it-up). Stop before step 2 there.
2. In Command Prompt, get your own copy and start it:

   ```sh
   git clone https://github.com/darrellchee/vibe-check
   cd vibe-check
   npm ci
   npm run dev
   ```

3. Open `https://your-site.vercel.app/setup`. You already ran the commands it shows, so check that the port is 3000 and press **Connect my computer**.
4. Your own copy opens at <http://localhost:3000/setup>. Press **Connect this computer** there.
5. Open a second Command Prompt in the same `vibe-check` folder and leave this running:

   ```sh
   npm run sync -- --provider all --watch
   ```

Closing the second window stops the uploads. Your site keeps showing the last ones. Run the same command again to carry on. You can close the first window when you are done with setup.

To start it with Windows, add the `npm run sync` command to a tool you trust, such as Task Scheduler. Vibe Check does not set that up for you.

To update your copy, run `git pull` and `npm ci` in the folder, then start the command again.
