# Allihies Retreat website

One-page website for **Allihies Cottage & Camps**, a healing home in the lower Himalayas near Dhanaulti (Uttarakhand). It covers healing and retreats, the cottage stay, Workaway volunteering, guest reviews and how to get there.

It is plain HTML, CSS and JavaScript: no build step, no frameworks, nothing to install.

## Files

```
index.html   the whole site: content, styles (in <style>) and scripts (in <script>)
img/         photos; each has a large version (name.jpg) and a phone version (name-800.jpg)
README.md    this file
```

## View it locally

Open `index.html` in a browser. To test it the way a web host serves it:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Common edits

All of these are in `index.html`. Search for the text you want to change.

| To change | Search for |
|---|---|
| Opening headline | `Come home to your` |
| Amit's letter | `A letter from Amit` |
| Healing sessions / retreats | `<!-- HEALING -->` |
| Cottage details and ways to stay | `<!-- STAY -->` |
| Seasons | `Four seasons, four colours` |
| Workaway | `<!-- WORKAWAY -->` |
| Reviews | `rv-wall` |
| Directions and questions | `<!-- ROUTE -->` |
| Phone, WhatsApp, email | `917895537440` and `aks3259@gmail.com` |
| Airbnb link | `airbnb.co.in/rooms/13683627` |

**Replacing a photo:** save the new photo under the same file name in `img/` (about 1600 px wide), plus a copy about 800 px wide as `name-800.jpg`.

## Sections, top to bottom

1. Opening, with chakra light, clouds and prayer flags
2. Four paths: healing, retreat, stay, volunteer
3. Snow-peaks panorama
4. Amit's letter, mandala and host card
5. Healing & Retreats (two tabs)
6. Stay: slideshow, cottage facts, a day at Allihies, ways to stay
7. Four seasons
8. Gallery
9. Workaway
10. Reviews
11. Getting here and good to know
12. Contact

Animations only run for the section on screen, and the page stays still for visitors who turn off motion in their device settings.

## Putting it online

Any static host works. Two free options:

- **GitHub Pages:** repository Settings → Pages → Source: deploy from branch → `main`, folder `/ (root)`.
- **Netlify:** drag the folder onto app.netlify.com/drop.

Then point a domain (for example allihies.in) at the host.

## Still to do

- Amit's current text and offerings (some text is from older emails)
- Original full-size photos of the cottage, rooms and camps, and one of Amit
- Google Maps pin, donation details, Workaway profile link
- An enquiry form (for example Formspree) once the site is hosted
