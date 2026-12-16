# Drop a Line — source: `content.ts`

Detail file for `library/drop-a-line.md`. Every word in the section, the placeholder email and links, avatar gradients, link columns and the giant word's lines.
Reproduce the file below verbatim at `src/sections/SmallMachines/content.ts` when building the section; the main document holds the integration rules, stack, fonts and load-bearing details.

## File: `src/sections/SmallMachines/content.ts`

```ts
/** Every word in the section. Small Machines is a fictional studio; the address and links are placeholders. */
export const EMAIL = 'hello@smallmachines.studio';

export const CONTACT = {
  tag: 'Two commissions open this winter',
  headline: {first: 'Give every click', lead: 'a little ', accent: 'theatre', tail: '.'},
  lede: 'We design and build tactile interface moments (buttons, toggles, reveals) for product teams who care how things feel.',
  rating: {score: '4.9', note: 'from 80+ product teams'},
  avatars: [
    {initials: 'AK', from: '#a9dcff', to: '#2f6bff'},
    {initials: 'MR', from: '#9fb4ff', to: '#2b2f8f'},
    {initials: 'JS', from: '#b8f0ec', to: '#127a8f'},
  ],
  cta: {label: 'Commission a button', href: `mailto:${EMAIL}?subject=A%20button%20commission`},

  brand: {name: 'Small Machines', tagline: 'Interfaces you can almost touch.', city: 'Edinburgh', timeZone: 'Europe/London'},
  columns: [
    {
      title: 'Cabinet',
      links: [
        {label: 'No. 01 Unfurl', href: '#/unfurl', top: true},
        {label: 'Next piece', href: '#', soon: true},
        {label: 'Requests', href: `mailto:${EMAIL}?subject=Button%20request`},
      ],
    },
    {
      title: 'Studio',
      links: [
        {label: 'About', href: '#'},
        {label: 'Process', href: '#'},
        {label: 'Journal', href: '#'},
        {label: 'Careers', href: '#'},
      ],
    },
    {
      title: 'Small print',
      links: [
        {label: 'Privacy', href: '#'},
        {label: 'Terms', href: '#'},
        {label: 'Licence', href: '#'},
      ],
    },
  ],
  copyright: '© 2026 Small Machines · Hand-made in Edinburgh',

  panel: {kicker: 'Write to the workshop', reply: 'usually within a few hours'},
  postcard: {
    title: 'Workbench notes',
    note: 'Once a month: new machines, and what broke along the way.',
    placeholder: 'you@studio.com',
    done: 'You’re on the list. First notes in December.',
    invalid: 'That address looks a little off.',
  },
  socials: ['X', 'Instagram', 'GitHub', 'Dribbble'],

  /** The giant word, one entry per line. */
  word: ['Drop', 'a line.'],
};

export type ContactLink = {label: string; href: string; soon?: boolean; top?: boolean};
```
