# Station Info

A small website for train stations in the UK and Europe. Type a station's name or code, like `euston` or `KGX`, and see its details and its next trains.

This is your work experience project. During your time with us you'll take it from an idea to a **live website on AWS** that anyone can open, the same way a software engineer does at work.

## The goal

By the end of the week, you can open your site on a server you set up yourself, search for a station, and see something like this:

```
London King's Cross  (KGX)
City        London
Country     England
Platforms   12

Next trains
14:00   Leeds                  Platform 6
14:30   Glasgow Central        Platform 7
...
```

The train times are a **sample timetable**, not real trains.

## What you'll learn

This week is as much about the *process* as the code.

| Step | What you'll do |
|---|---|
| Plan | Work from tickets (GitHub Issues) with clear acceptance criteria |
| Build | Write the JavaScript yourself: search, station card and departures |
| Test | Write automated tests with Vitest |
| Review | Open pull requests and get them reviewed |
| Automate | Set up CI with GitHub Actions so tests run on every PR |
| Package | Put the site in a Docker container with nginx |
| Ship | Deploy the container to a server on AWS using the AWS console |
| Observe | Look at the logs of your running service |
| Show | Demo it to the team |

## What's already done for you

- The station data (`data/stations.json`, 36 stations across the UK and Europe) and a sample timetable (`data/departures.json`). The station details are approximate and the train times are made up, so it's practice data, not for planning a journey.
- A very basic page: a title, a search bar and a button (`index.html`), with some starter styles in `css/styles.css`.
- One small example test (`tests/example.test.js`) so you can see what a test looks like.

There's **no JavaScript yet**. You write all of it: loading the data, making the button work, searching, and showing the results. Then you write tests for it, and get the site packaged, tested automatically and deployed. The tickets tell you what each piece should do, and where to put it so it can be tested.

Getting stuck is normal and expected. Search the web, read MDN, try things, and ask when you've been stuck for more than 15 minutes.

## Getting started

### 1. Check what you already have

Open **Terminal** (press `Cmd + Space`, type `Terminal`, press Enter) and run these three commands, one at a time:

```bash
node --version
npm --version
git --version
```

- If each one prints a version number, and `node` shows **v22 or higher**, you're ready. Skip to step 3.
- If you see `command not found`, or `node` is older than v22, do step 2 for the missing parts.

You'll also want a code editor. [Visual Studio Code](https://code.visualstudio.com/) is a good choice.

### 2. Install anything that's missing (Mac)

**Node.js and npm** (they come together):
1. Go to <https://nodejs.org> and download the **LTS** version for macOS (the `.pkg` installer). It works on Intel Macs.
2. Open the downloaded file and click through the installer.
3. **Close Terminal and open it again**, then run `node --version` and `npm --version` to check.

If you already use Homebrew, `brew install node` does the same job.

**Git:** run `git --version`. If Git isn't installed, your Mac will offer to install the "command line developer tools". Click **Install** and wait for it to finish (it can take a few minutes).

**Tell Git who you are** (one time only; use the name and email of your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Sign in to GitHub from the terminal** so you can push your work:
1. Download the GitHub CLI installer for macOS from <https://cli.github.com> and run it.
2. In a new Terminal window, run `gh auth login`. Choose **GitHub.com**, then **HTTPS**, then say **Yes** to authenticating Git, and follow the steps in your browser.

Docker comes later (see [docs/docker.md](docs/docker.md)).

### 3. Get the project

```bash
git clone <the URL of your repo>
cd <your-repo-name>
npm install
```

Start the site:

```bash
npm run dev
```

Open the address it prints (usually <http://localhost:3000>).

Run the tests:

```bash
npm test
```

## How we work

1. Pick up a ticket from the Issues list.
2. Make a branch: `git checkout -b 03-search-and-station-card`
3. Make small commits with clear messages.
4. Push and open a pull request using the template.
5. A reviewer comments, you tweak, then it gets merged.
6. Close the ticket and take the next one.

Don't commit directly to `main`, and never commit passwords or keys.

## Project layout

```
index.html            the page: a title, a search bar and a button
css/styles.css        the look (change the colours at the top of the file)
js/                   your JavaScript (you create this folder). The tickets suggest:
  main.js               connects the page to your code
  search.js             finding stations
  card.js               the station card and messages
  departures.js         the next trains
data/                 stations.json and departures.json
tests/                automated tests
tickets/              the ticket text, in case you want to read it offline
docs/                 guides (start with docker.md)
```

## Stretch goals

Finished early? Try these:

- **A map.** Each station in `stations.json` has a `lat` and `lng`. Show the station on a map using [Leaflet](https://leafletjs.com/) and OpenStreetMap (free, no key needed).
- Suggestions that appear as you type (the page only searches when you press the button).
- Remember your last search.
- Push your image to Amazon ECR instead of GitHub's registry.
- Send your container's logs to CloudWatch.
