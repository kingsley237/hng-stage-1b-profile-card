HNG Stage 1b - Profile Card


Live demo: https://kingsley237.github.io/hng-stage-1b-profile-card/

What is in the card

- Name and role
- Short biography
- Avatar image from DiceBear (SVG, no external JS required)
- Current epoch time in milliseconds, updated every second
- Social links: Twitter, GitHub, LinkedIn — all open in new tab with rel="noopener noreferrer"
- Hobbies list
- Dislikes list

Design decisions

- Two-layout approach: on mobile, a top banner sits behind the avatar. On 640px and above, the layout switches to a sidebar (avatar left, content right). This is achieved with a single media query and CSS flexbox — no JavaScript needed for the layout switch.
- The avatar appears in both the mobile and desktop layouts as separate `<img>` elements. Both carry `data-testid="test-user-avatar"` so automated tests find the attribute at any viewport width.
- The epoch time display uses `toLocaleString('en-US')` for readability but also stores the raw millisecond value in a `data-ms` attribute on the element for programmatic access.
- The pulsing green dot next to the time is a visual affordance indicating the value is live.

Accessibility notes

- Meaningful `alt` text on the avatar image describing who the person is.
- All three social links have `aria-label` attributes noting that they open in a new tab.
- The time element has `aria-live="polite"` so screen readers can be notified of updates.
- All list elements use `role="list"` in addition to `<ul>/<li>` for maximum screen reader compatibility.
- Every section is labelled with `aria-labelledby` pointing to its `<h3>`.
- Full keyboard navigation: tab through all three social links, each is focusable with a visible focus ring.
- WCAG AA contrast maintained throughout.

Run locally

Open `index.html` in any browser. No build step, no server required.
