# superflow-github-app-test

Dummy repo for testing Superflow: the GitHub App trigger, and site checks on a test landing page.

## Test landing page

`index.html` is a landing page for Fernwick, a made-up plant delivery company. It has these planted mistakes:

**Spelling**
- "Servise" in the page title and footer
- "Welcom", "definately", "recieve", "seperate", "Replacments", "acommodate", "adress"

**Grammar**
- "your plants is our passion", "We delivers", "Every plant are", "Each plant come"
- "the the door" (repeated word)
- "you're home", "you're door" (should be "your")
- "our expert's", "Two plant's" (wrong apostrophes)
- "Its that simple", "we cant" (missing apostrophes)
- "no questions ask", "All right reserved"
- "Less plants" (should be "fewer"), "Me and my team" (should be "My team and I")
- "Their is" (should be "There is"), "weather you have" (should be "whether")

**Content**
- Lorem ipsum left in the second feature card
- Price mismatch: $19/month in the hero, $21/month in the plan
- Phone number is too short: (555) 555-55
- Copyright year is 2019
- Odd capitalization: "about Us", "CONTACT", "care guides included", "Fresh From The Greenhouse"
- "Get Started Today!!" (double exclamation mark)

**Links**
- "Get Started Today!!" goes to `#`
- `about.html`, `pricing.html`, `privacy.html` and `terms.html` don't exist
- `fernwick-plants.example/signup` and `/blog` don't resolve

**Accessibility**
- Hero image is missing (`images/hero-plant.png`) and has empty alt text
- The three feature icons have no alt attribute
- The email field has no label
- Heading levels skip from h1 to h4
- Low-contrast grey text under the plan

## Test pushes

- 2026-12-07: test push to fire the Superflow GitHub App trigger.
- 2026-12-14T12:12:51Z: test push.
- 2026-12-15T07:00:14Z: test pull request.
- 2026-12-15T08:17:05Z: test pull request.
