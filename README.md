# GitHub Profile Finder

Type any GitHub username and see their profile, stats and most recently updated repositories. Built with plain HTML, CSS and JavaScript using the public GitHub API. No frameworks, no API key, no build step.

**Live demo:** https://kennedy07g.github.io/github-profile-finder/

![GitHub Profile Finder screenshot](screenshot.png)

## Features

- Search any GitHub user
- Avatar, name, bio, location and join date
- Repository, follower and following counts
- Six most recently updated repositories with language, stars and forks
- Handles unknown users, rate limits and network errors
- Responsive, works on phone and desktop

## Run it locally

```bash
git clone https://github.com/Kennedy07g/github-profile-finder.git
cd github-profile-finder
```

Then open `index.html` in any browser. An internet connection is needed.

## Notes

The GitHub API allows 60 unauthenticated requests per hour per IP address. If you hit the limit, wait a while and try again.

## Roadmap

- [ ] Sort repositories by stars
- [ ] Compare two users side by side
- [ ] Show top languages
- [ ] Dark / light theme toggle

## License

MIT
