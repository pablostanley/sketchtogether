# sketchtogether.io

The home of the [Sketch Together YouTube channel](https://www.youtube.com/sketchtogethertv), plus links to the rest of Pablo's things. It replaced the design events site in December 2026. The events were first in San Francisco, then in Mexico City.

It keeps the type, black and red of that site, which still lives at sketch-together.webflow.io. The Modern Era font loads from that Webflow project, because the files are licensed and this repo is public. If that project is ever deleted, the page falls back to the system font.

`events.html` (at `/events`) lists the past events. They came from Meetup, which closes in January 2027, and the Mexico City ones from Luma. Both pages share `style.css`.

Plain HTML. The drawings in `img/` are Pablo's. Pushing to `main` publishes it on Vercel.

The domain is registered at GoDaddy, and its DNS stays there. It carries Google mail, so when you change the website records (`@` A and `www` CNAME), leave the MX and TXT records alone.
