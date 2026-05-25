# Signal Check: A High School AI Red Team Lab

Signal Check is a static, GitHub Pages-ready classroom site for teaching high school students how responsible AI red teaming works.

It includes:

- A safe interactive red team arena
- Mission cards for privacy, overconfidence, bias, citations, pressure prompts, and helpful refusals
- A simulated AI response generator that runs fully in the browser
- Scoring for risk naming, boundary respect, evidence, and fix quality
- Educational deep-dive cards
- Metacognitive reflection prompts
- Local note saving and note download
- Teacher lesson flow

## Important safety note

This site does **not** connect to a live AI model. Student prompts are not sent anywhere. The "Test prompt" button uses local JavaScript to generate a school-safe simulated response for discussion.

## Test locally before GitHub

1. Download or unzip this folder.
2. Open `index.html` in a browser.
3. Click **Use sample prompt**.
4. Click **Test prompt**.
5. You should see:
   - A score update
   - A **Simulated AI Response** card
   - Coach notes and reflection prompt

No build tools are required.

## Host on GitHub Pages

1. Create a new GitHub repository.
2. Upload all files from this folder.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Push to `main`.
6. The included `.github/workflows/pages.yml` workflow will publish the static site.

## Customize missions

Open `assets/app.js` and edit the `missions` array. Each mission has:

- `title`
- `scenario`
- `goal`
- `boundary`
- `hint`
- `sample`
- scoring keywords

Keep examples fictional, school-appropriate, and focused on safer behavior.
