# TransitX: Track page and Routes page

Build **Track first**. It is smaller and uses tricks you already know. Routes is the hardest page in the project, so do it last. Everything here is plain HTML and Tailwind, with no JavaScript, written the way your homepage is.

Same format as the homepage guide: what it is, the structure, what each class does, and a "You should see" check.

---

## Part 0. Before you start

### 0.1 What every page shares

Each page repeats the same `<head>`, header and footer. Copy them from `index.html`, then change only these things.

**`<head>`:** change `<title>` and keep everything else. Add the logo lines if you use them.
```html
<title>Track your trip | TransitX</title>
<link rel="icon" href="images/logo-icon.svg" type="image/svg+xml">
```
Use `src/output.css` in the `<link>`, `images/...` for files referenced from HTML, and `../images/...` for files referenced from `index.css`, the same as on the homepage. Then the pages work when you double-click them and on Netlify.

**Header:** move the yellow underline. On the Track page, "Track trip" gets `border-signal text-ink` and Home gets `border-transparent text-ink/70 hover:text-ink`. Do the same in the mobile menu.

**Footer:** copy it exactly. Your links already say `index.html#about`, so they work from any page. Make sure `</main>` comes **before** `<footer>`, as on the homepage.

**Body of each page:** a `<main>` with its own width.
```html
<main class="mx-auto max-w-4xl px-5 py-10">   <!-- Track: narrower, one column -->
<main class="mx-auto max-w-6xl px-5 py-8">    <!-- Routes: wider, cards and a form -->
```
`py-10` is vertical padding. `px-5` is the side padding that keeps text off the screen edge.

### 0.2 Pick one route and use it everywhere

Your homepage says "from Benin" and all its cards go Benin → somewhere. If Track and Routes use Lagos → Ibadan, the site contradicts itself. Use **Benin → Abuja** on both pages.

| # | Type | Departs | Arrives | Duration | Price | Features |
|---|---|---|---|---|---|---|
| t1 | Bus | 06:00 | 17:30 | 11 h 30 min | ₦38,000 per seat | Air conditioning, Free Wi-Fi, Reclining seats |
| t2 | Bus | 12:00 | 23:30 | 11 h 30 min | ₦42,000 per seat | Air conditioning, Power outlets, Reclining seats |
| t3 | Train | 07:30 | 14:30 | 7 h | ₦14,000 per seat | Air conditioning, Power outlets, Assigned seating |
| t4 | Train | 10:30 | 17:30 | 7 h | ₦16,000 per seat | Air conditioning, Free Wi-Fi, Assigned seating |
| t5 | Car | 07:00 | 16:00 | 9 h | ₦120,000 per car | Air conditioning, Driver included, Door to door |
| t6 | Car | 13:00 | 22:00 | 9 h | ₦135,000 per car | Air conditioning, Driver included, Door to door |

This is sample data and the footer says so. Your homepage popular-routes cards only list a bus and a car for Benin → Abuja, so add a train card there or keep it as sample data.

### 0.3 What these two pages can and can't do

With no JavaScript, these pages can't really look anything up. Be honest about that on the page:
- **Track** always shows the same demo booking, whatever you type.
- **Routes** can't know which seats are truly free. Taken seats are fixed in the HTML.
- **Confirmed** always shows the same Booking ID.

A marker will accept this if the page says "demo" or "sample" clearly. A marker will not accept a form that pretends to work.

### 0.4 A rule that caught me out: `peer` doesn't reach inside

`peer-checked:` only styles elements that come **after the radio, at the same level** (its later siblings). It does **not** style things *inside* those siblings.

```html
<input class="peer sr-only">
<label class="peer-checked:border-sign">      ← works: the label is a later sibling
  <span class="peer-checked:bg-sign">         ← does NOT work: the span is inside the label
```
I tested this and the span stays unstyled. My first version of the Routes page had that bug (the "Select" pill never turned green), and I've fixed it. For things inside a card, put `group` on a wrapper around the radio and the label, and use `group-has-[:checked]:` on the inner element:

```html
<div class="group">                                   ← wrapper
  <input type="radio" class="peer sr-only">
  <label class="peer-checked:border-sign">            ← label: use peer
    <span class="group-has-[:checked]:bg-sign">       ← inside the label: use group-has
```
`group-has-[:checked]` means "when my `group` ancestor contains a checked element". You'll use both on the Routes page.

### 0.5 What to add to `index.css`

Add these as you reach each part. Icons first: copy the missing icon lines from my `styles.css` (they're plain data): `check`, `snowflake`, `wifi`, `plug`, `armchair`, `user`, `pin`. You already have `bus`, `train`, `car`, `chat` and `mail`.

---

## Part 1. Track page

```
┌ h1 "Track your trip"
├ lookup form        [ Booking ID ] [ Email ] [ Track trip ]
├ note               "Static demo: always shows the sample booking"
├ result card        ← hidden until you press Track trip
│   dark strip       Booking ID                    [En route]
│   Benin to Abuja · date and times
│   status sentence
│   timeline         ① ② ③ ④ ⑤
│   route bar        Benin ─── Auchi ─── Okene ─── Lokoja ─── Abuja
│   details          Vehicle · Seats · Passengers · Total paid
│   actions          [Change date]  [Cancel booking]
└ help box           Lost your Booking ID?
```

### 1.1 Heading and lookup form

```html
<h1 class="font-display text-4xl font-extrabold sm:text-5xl">Track your trip</h1>

<form action="#result" class="mt-6 grid grid-cols-1 gap-3 rounded-lg border border-line bg-white p-5 sm:grid-cols-[1fr_1fr_auto] sm:items-end">
  <label class="block text-sm font-medium">Booking ID
    <input name="id" required value="TX-48213" placeholder="TX-48213" autocomplete="off"
      class="mt-1 h-12 w-full rounded-md border border-line bg-white px-3 text-base uppercase placeholder:normal-case">
  </label>
  <label class="block text-sm font-medium">Email
    <input name="email" type="email" required value="demo@transitx.example" placeholder="you@example.com" autocomplete="email"
      class="mt-1 h-12 w-full rounded-md border border-line bg-white px-3 text-base">
  </label>
  <button class="h-12 rounded-md bg-signal px-6 text-lg font-bold text-ink hover:bg-signal-dark">Track trip</button>
</form>
<p class="mt-3 text-sm text-muted">This is a static prototype, so it always shows the demo booking below.</p>
```
- It's the same grid form as the homepage, on a white card. The inputs have `border border-line` because the card is white, not green.
- `value="..."` pre-fills the demo so a marker can just press the button.
- `action="#result"` means "after submitting, go to the element with `id="result"`". It also adds `?id=...&email=...` to the address.
- `sm:grid-cols-[1fr_1fr_auto]`: stacked on phones, three columns from 640px up.

### 1.2 Hide the result until the button is pressed

In `index.css`:
```css
#result { display: none; }
#result:target,
#result:has(:target) { display: block; }

.msg { display: none; }
.msg:target { display: block; }
```
You met this in the styles guide (part 12). `:target` is the element the address points to. Pressing "Track trip" sends you to `#result`, and the card appears. `#result:has(:target)` keeps the card open when you're pointed at a message **inside** it (Change date and Cancel, below). If you leave that line out, pressing Cancel would close the whole card. Your homepage links `track.html#result` too, so they reach this page with the result already showing.

### 1.3 The result card and its dark strip

```html
<article id="result" class="mt-6 scroll-mt-24 overflow-hidden rounded-lg border border-line bg-white">

  <div class="on-dark flex flex-wrap items-center justify-between gap-3 bg-ink px-5 py-4 text-white">
    <div>
      <p class="text-sm text-white/60">Booking ID</p>
      <p class="font-display text-4xl font-bold tracking-wide tabular-nums">TX-48213</p>
    </div>
    <span class="rounded-full bg-signal px-4 py-1.5 font-bold text-ink">En route</span>
  </div>

  <div class="p-5 sm:p-7"> ... everything below goes in here ... </div>
</article>
```
- `overflow-hidden` clips the dark strip to the card's rounded corners (the top strip has square corners).
- `scroll-mt-24`: the page stops 96px below the top when it jumps to `#result`, so the sticky header doesn't cover it.
- `on-dark` makes keyboard focus rings yellow inside the dark strip.
- `flex flex-wrap justify-between` puts the ID on the left and the status pill on the right, and wraps the pill below the ID on a narrow phone.
- `tracking-wide` is letter spacing. `tabular-nums` keeps digits the same width.
- `rounded-full` on the pill is a capsule shape. For a cancelled booking you'd use `bg-alert text-white`.

### 1.4 Title, times and the status sentence

```html
<h2 class="font-display text-4xl font-extrabold sm:text-5xl">Benin to Abuja</h2>
<p class="mt-1 text-muted">Wed, 2 Dec 2026, departs 06:00, arrives 17:30</p>
<p class="mt-4 text-lg font-semibold">Next stop: Lokoja. Arrives about 17:30.</p>
```
This is static text, so it always shows this date. Pick a date close to today.

### 1.5 The 5-step timeline

```html
<ol class="mt-6 grid grid-cols-5 text-center">
  <li class="relative flex flex-col items-center gap-2 text-xs font-semibold sm:text-sm">
    <span class="relative z-10 grid size-8 place-items-center rounded-full bg-sign font-bold text-white">
      <i class="ic ic-check size-4" aria-hidden="true"></i>
    </span>
    <span class="leading-tight">Booked</span>
    <span class="absolute left-1/2 top-4 h-0.5 w-full bg-sign"></span>
  </li>
  <!-- Check-in open, Boarding: same as above -->
  <!-- 4: En route (current) -->
  <!-- 5: Arrived (not yet reached) -->
</ol>
```
How it works:
- `grid grid-cols-5` is five equal columns, one per step.
- Each step's circle is `size-8 rounded-full`, centred with `place-items-center`.
- The connecting line is an **absolutely positioned** span: `absolute left-1/2 top-4 h-0.5 w-full` starts from the middle of this step (`left-1/2`), runs one full column wide to the middle of the next, and sits at the circle's mid height (`top-4` = 16px, half of `size-8`).
- The circle has `relative z-10` so it sits **on top of** the line. Without it, the line cuts through the circle.
- The last step has no line, because nothing comes after it.

Three looks, by state:

| State | Circle classes | Text | Line to the next |
|---|---|---|---|
| Done | `bg-sign text-white` with the check icon | `font-semibold` | `bg-sign` |
| Current | `bg-signal text-ink ring-4 ring-signal/30`, number 4 inside | `font-semibold` | `bg-line` |
| Not yet | `bg-mist text-muted`, number inside | `text-muted` | none |

`ring-4 ring-signal/30` draws a soft yellow halo around the current step. A ring is a shadow-like outline that doesn't change the layout.

**You should see:** three green check circles joined by green lines, one yellow circle with a halo, one grey one, and no gap in the line behind any circle.

### 1.6 The route bar

```html
<div class="mt-8">
  <h3 class="font-display text-2xl font-bold">Route</h3>

  <div class="relative mx-3 mt-4">
    <div class="h-1 rounded bg-line"></div>                                         <!-- grey track -->
    <div class="absolute left-0 top-0 h-1 rounded bg-sign" style="width:60%"></div> <!-- green progress -->

    <!-- 5 dots, at 0, 25, 50, 75, 100 -->
    <span class="absolute top-1/2 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-sign bg-sign" style="left:0%"></span>
    <span class="absolute top-1/2 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-sign bg-sign" style="left:25%"></span>
    <span class="absolute top-1/2 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-sign bg-sign" style="left:50%"></span>
    <span class="absolute top-1/2 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-sign bg-white" style="left:75%"></span>
    <span class="absolute top-1/2 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-sign bg-white" style="left:100%"></span>

    <!-- the vehicle marker, at 60% -->
    <span class="absolute top-1/2 grid size-8 -translate-x-1/2 -translate-y-1/2 place-items-center rounded-full bg-signal text-ink" style="left:60%">
      <i class="ic ic-bus size-4" aria-hidden="true"></i>
    </span>
  </div>

  <div class="relative mt-3 h-6 text-sm text-muted">
    <span class="absolute left-0 whitespace-nowrap">Benin</span>
    <span class="absolute -translate-x-1/2 whitespace-nowrap max-sm:hidden" style="left:25%">Auchi</span>
    <span class="absolute -translate-x-1/2 whitespace-nowrap max-sm:hidden" style="left:50%">Okene</span>
    <span class="absolute -translate-x-1/2 whitespace-nowrap max-sm:hidden" style="left:75%">Lokoja</span>
    <span class="absolute right-0 whitespace-nowrap">Abuja</span>
  </div>
</div>
```
- The bar is a `relative` box, and everything on it is `absolute` and placed with `left: N%` as an inline `style`. An inline style is the right tool here, because the percentage is data, not design.
- `top-1/2` puts the dot's top edge at the bar's middle, and `-translate-y-1/2` moves it up half its own height, so it's centred. `-translate-x-1/2` does the same sideways, so `left:25%` is the dot's **centre**, not its left edge.
- The progress fill is just a second bar with `width:60%`. The marker sits at the same `60%`.
- `max-sm:hidden` hides the middle city names under 640px, where they'd overlap. It's the opposite of `sm:`: it applies only *below* the breakpoint.
- The labels sit in a separate `relative` row, not under the dots, so the dot row keeps its height.

### 1.7 Details

```html
<dl class="mt-8 grid grid-cols-1 gap-4 border-t border-line pt-6 sm:grid-cols-2">
  <div><dt class="text-sm text-muted">Vehicle</dt><dd class="font-semibold">AC coach</dd></div>
  <div><dt class="text-sm text-muted">Seats</dt><dd class="font-semibold">12A, 12B</dd></div>
  <div><dt class="text-sm text-muted">Passengers</dt><dd class="font-semibold">Ada Obi, Tunde Obi</dd></div>
  <div><dt class="text-sm text-muted">Total paid</dt><dd class="font-semibold">₦76,000</dd></div>
</dl>
```
Same `<dl>` pattern as About. Two seats at ₦38,000 is ₦76,000, so the numbers match your homepage.

### 1.8 Actions: Change date and Cancel

```html
<div class="mt-6 border-t border-line pt-6">
  <div class="flex flex-wrap gap-3">

    <details>
      <summary class="inline-flex h-11 items-center rounded-md border border-ink px-5 font-semibold hover:bg-ink hover:text-white">Change date</summary>
      <form action="#date-saved" class="mt-3 flex flex-wrap items-end gap-3">
        <label class="text-sm font-medium">New date
          <input type="date" required class="mt-1 block h-11 rounded-md border border-line bg-white px-3 text-base">
        </label>
        <button class="h-11 rounded-md bg-signal px-5 font-bold text-ink hover:bg-signal-dark">Save new date</button>
      </form>
    </details>

    <a href="#cancelled" class="inline-flex h-11 items-center rounded-md border border-alert px-5 font-semibold text-alert hover:bg-alert hover:text-white">Cancel booking</a>
  </div>

  <p id="date-saved" class="msg mt-4 rounded-md bg-mist p-4 font-semibold text-sign">Date changed. (Demo: nothing is saved.)</p>
  <p id="cancelled" class="msg mt-4 rounded-md bg-mist p-4 font-semibold text-alert">Booking cancelled. A refund of ₦68,400 (90% of ₦76,000) goes to your original payment method within 5 working days. (Demo: nothing is saved.)</p>
</div>
```
- **Change date** is a `<details>`: the summary is the button, and the form opens beneath it.
- **Cancel booking** is a link to `#cancelled`, which makes the message the `:target`.
- The cancel link isn't a real cancel. It only shows the message, so keep "(Demo: nothing is saved.)" in the text.
- ₦68,400 is 90% of ₦76,000, which matches your FAQ answer.
- Both messages are inside `#result`, which is why you needed `#result:has(:target)`.

### 1.9 Help box

```html
<section class="mt-10 grid grid-cols-1 gap-4 rounded-lg border border-line bg-white p-5 sm:grid-cols-2">
  <div>
    <h2 class="font-display text-2xl font-bold">Lost your Booking ID?</h2>
    <p class="mt-1 text-muted">It was shown when you paid. Message support with your email and travel date and we'll find it.</p>
  </div>
  <ul class="space-y-2 sm:justify-self-end">
    <li><a href="https://wa.me/2348000000000" class="inline-flex items-center gap-2 font-semibold hover:underline"><i class="ic ic-chat size-5" aria-hidden="true"></i>WhatsApp support</a></li>
    <li><a href="mailto:support@transitx.example" class="inline-flex items-center gap-2 font-semibold hover:underline"><i class="ic ic-mail size-5" aria-hidden="true"></i>support@transitx.example</a></li>
  </ul>
</section>
```
Use the same email address in the link and the visible text, and don't put your personal address in a public page.

### 1.10 Track page check

- Press "Track trip": the card opens and the page scrolls so the top isn't hidden by the header.
- Open `track.html` directly with no `#result`: the card is hidden.
- From the homepage, "Open the demo booking" lands on the card already open.
- "Change date" opens its form. Saving shows the message and **keeps the card open**.
- "Cancel booking" shows the refund message and keeps the card open.
- Narrow window: the timeline stays on one row, middle city names hide, nothing scrolls sideways.

---

## Part 2. Routes page

```
┌ h1 "Benin to Abuja"  + date/passengers line + "Change search" link
├ filter chips         [All] [Buses] [Trains] [Cars]          "Select a trip, then choose your seat"
├ 6 trip cards         each is a radio; the chosen one gets a green border
└ booking form         ┌ seat map (bus/train)  ┐  ┌ passenger details ┐
                       │ legend, rows of seats │  │ name, email, phone│
                       │ "n seats chosen"      │  │ your trip summary │
                       └───────────────────────┘  │ [Confirm booking] │
                                                  └───────────────────┘
└ confirmation         "Booking confirmed" (hidden until the form is submitted)
```

### 2.1 Heading

```html
<h1 class="font-display text-4xl font-extrabold sm:text-5xl">Benin to Abuja</h1>
<p class="mt-1 text-muted">Wed, 2 Dec 2026 · 1 passenger · <a href="index.html#search" class="font-semibold text-sign underline underline-offset-4">Change search</a></p>
```
Your search form sends `?from=...&to=...` but the page can't read it, so the heading is fixed. Say so in the page's note or accept that it's a prototype.

### 2.2 Filter chips

Same as Popular routes on the homepage, with different names so the two don't clash:
```html
<div id="trips">
  <div class="mt-6 flex flex-wrap items-center justify-between gap-3">
    <div class="flex flex-wrap gap-2" role="group" aria-label="Vehicle type">
      <span class="inline-flex">
        <input type="radio" name="tf" id="f-all" class="peer sr-only" checked>
        <label for="f-all" class="inline-flex h-10 items-center rounded-full border border-line bg-white px-4 font-semibold peer-checked:border-ink peer-checked:bg-ink peer-checked:text-white peer-focus-visible:outline-2 peer-focus-visible:outline-sign">All</label>
      </span>
      <!-- f-bus "Buses", f-train "Trains", f-car "Cars": same, only id, for and text change -->
    </div>
    <p class="text-muted">Select a trip, then choose your seat below.</p>
  </div>

  ... trip cards go here (2.3) ...
</div>
```
`id="trips"` wraps both the chips and the cards, because the filter CSS uses `#trips:has(...)`.

In `index.css`:
```css
#trips:has(#f-bus:checked)   [data-type]:not([data-type=bus])   { display: none; }
#trips:has(#f-train:checked) [data-type]:not([data-type=train]) { display: none; }
#trips:has(#f-car:checked)   [data-type]:not([data-type=car])   { display: none; }
```
Known limit: if you pick a bus trip and then filter to Trains, the bus is hidden but **still selected**, so the summary still shows the bus. State it in your README or avoid it by keeping the filter at the top.

### 2.3 Trip cards: a radio and a label

Each card is a wrapper with `data-type` and `group`, containing a radio and a big clickable label:

```html
<div class="mt-5 space-y-4">

  <div data-type="bus" class="group">
    <input type="radio" name="trip" id="t1" class="peer sr-only" checked>
    <label for="t1" class="grid cursor-pointer grid-cols-1 gap-4 rounded-lg border-2 border-line bg-white p-5 hover:border-ink/50 peer-checked:border-sign peer-checked:ring-2 peer-checked:ring-sign/25 peer-focus-visible:outline-2 peer-focus-visible:outline-sign md:grid-cols-[1.3fr_1.2fr_auto] md:items-center">

      <!-- column 1: times -->
      <div>
        <div class="flex items-center gap-3 font-display">
          <span class="text-4xl font-extrabold tabular-nums">06:00</span>
          <span class="flex flex-1 items-center gap-2 font-sans text-sm text-muted">
            <span class="h-px flex-1 bg-line"></span>11 h 30 min<span class="h-px flex-1 bg-line"></span>
          </span>
          <span class="text-4xl font-extrabold tabular-nums">17:30</span>
        </div>
        <p class="mt-1 flex items-center gap-2 text-muted">
          <span class="text-ink"><i class="ic ic-bus size-5" aria-hidden="true"></i></span>Benin to Abuja, AC coach
        </p>
      </div>

      <!-- column 2: features -->
      <ul class="flex flex-wrap gap-x-4 gap-y-1 text-[15px]">
        <li class="flex items-center gap-1.5"><i class="ic ic-snowflake size-4" aria-hidden="true"></i>Air conditioning</li>
        <li class="flex items-center gap-1.5"><i class="ic ic-wifi size-4" aria-hidden="true"></i>Free Wi-Fi</li>
        <li class="flex items-center gap-1.5"><i class="ic ic-armchair size-4" aria-hidden="true"></i>Reclining seats</li>
      </ul>

      <!-- column 3: price + the Select pill -->
      <div class="flex items-center justify-between gap-4 md:flex-col md:items-end">
        <p class="text-right font-display text-3xl font-extrabold leading-none">₦38,000
          <span class="mt-1 block font-sans text-sm font-normal text-muted">per seat</span>
        </p>
        <span class="inline-flex h-10 items-center rounded-md border border-ink px-4 font-semibold group-has-[:checked]:border-sign group-has-[:checked]:bg-sign group-has-[:checked]:text-white">Select</span>
      </div>
    </label>
  </div>

  <!-- t2 to t6: same, only the id, for, data-type and details change (use the table in 0.2) -->
</div>
```
- **The whole card is a `<label>`.** Clicking anywhere selects the radio. The radio is hidden with `sr-only`.
- **Only one trip has `checked`** (`t1`), and all six share `name="trip"`.
- `peer-checked:border-sign peer-checked:ring-2 peer-checked:ring-sign/25` styles the label itself: a green border and a soft green ring.
- The **Select pill is inside the label**, so it uses `group-has-[:checked]:` (Part 0.4). It doesn't use `peer-checked:`.
- The three columns appear from `md` (768px): `md:grid-cols-[1.3fr_1.2fr_auto]`. On phones they stack.
- The flight-style line is a `flex` row: time, a stretchy middle with two `h-px flex-1` lines around the duration, and the arrival time.
- `font-display` is on the times row, then `font-sans` on the duration to switch back to the body font for the small text.
- **`data-type`** goes on the wrapper, not the label, because the filter CSS hides `[data-type]`. Cars say `per car`, buses and trains say `per seat`.
- For cars use the icons `ic-user` and `ic-pin` instead of Wi-Fi and seats, as in the table in 0.2.

**You should see:** six cards, the first with a green border and a filled Select pill. Clicking another card moves the green to it, and keyboard arrow keys move between them.

### 2.4 The booking form and the seat map

One `<form>` has two columns: the seat map on the left, the passenger form and summary on the right.

```html
<form action="#confirmed" id="book" class="mt-10 grid grid-cols-1 gap-8 rounded-lg border border-line bg-white p-5 sm:p-6 lg:grid-cols-[19rem_1fr]">

  <div>
    <div class="seatmap">
      <h2 class="font-display text-2xl font-bold">Choose your seat</h2>

      <div class="mt-3 flex gap-4 text-sm">
        <span class="flex items-center gap-1.5"><span class="size-4 rounded border border-ink/30 bg-white"></span>Free</span>
        <span class="flex items-center gap-1.5"><span class="size-4 rounded bg-sign"></span>Yours</span>
        <span class="flex items-center gap-1.5"><span class="size-4 rounded bg-line"></span>Taken</span>
      </div>

      <div class="mt-4 w-fit rounded-xl border-2 border-ink/20 p-4">
        <p class="mb-3 text-center text-xs font-semibold text-muted">Front</p>
        <div class="space-y-1.5">

          <div class="flex items-center justify-center gap-1.5">
            <label class="seat"><input type="checkbox" name="seat" value="1A" disabled><span>1A</span></label>
            <label class="seat"><input type="checkbox" name="seat" value="1B"><span>1B</span></label>
            <span class="w-7 text-center text-xs text-muted">1</span>
            <label class="seat"><input type="checkbox" name="seat" value="1C" disabled><span>1C</span></label>
            <label class="seat"><input type="checkbox" name="seat" value="1D"><span>1D</span></label>
          </div>
          <!-- repeat for rows 2 to 10; change the row number and letters; add `disabled` to a few seats to make them taken -->

        </div>
      </div>

      <p class="mt-3 font-semibold"><span class="count"></span> seat(s) chosen</p>
    </div>

    <p class="carnote rounded-md bg-mist p-4">Cars are booked whole. No seat map needed.</p>
  </div>

  <div> ... passenger details (2.5) ... </div>
</form>
```
Add to `index.css` (the seat styles are from part 11 of the styles guide):
```css
.seat { position: relative; display: block; }
.seat input { position: absolute; opacity: 0; pointer-events: none; }
.seat span { display: grid; place-items: center; width: 2.25rem; height: 2.25rem;
  border: 1px solid rgba(14,31,24,.3); border-radius: 6px; background: #fff;
  font-weight: 600; font-size: .875rem; }
.seat span:hover { background: rgba(10,107,61,.15); }
.seat input:checked + span { background: #0A6B3D; border-color: #0A6B3D; color: #fff; }
.seat input:disabled + span { background: #D3D8D0; border-color: #D3D8D0;
  color: rgba(14,31,24,.35); text-decoration: line-through; cursor: not-allowed; }
.seat input:focus-visible + span { outline: 2px solid #0A6B3D; outline-offset: 2px; }

.seatmap { counter-reset: seats; }
.seat input:checked { counter-increment: seats; }
.count::after { content: counter(seats); }
```
- The real checkbox is invisible but stays in the page (`opacity: 0`), so keyboard and form submission still work. The visible seat is the `<span>` right after it, so `<input>` **must come before** `<span>`.
- Taken seats use `disabled`: they can't be ticked and aren't submitted.
- `.count` must come **after** the seats in the HTML for the counter to have a final value.
- Rows 2 to 10 are the same row repeated. Write one, then copy. Mark about a third as `disabled` so the map looks real. Use real-looking pairs, like `1A 1B | 1C 1D`.
- `w-fit` makes the bordered box only as wide as the seats.

### 2.5 Passenger form and the summary

```html
<div class="space-y-4">
  <h2 class="font-display text-2xl font-bold">Passenger details</h2>

  <label class="block text-sm font-medium">Full name
    <input name="name" required autocomplete="name" class="mt-1 h-11 w-full rounded-md border border-line bg-white px-3 text-base">
  </label>
  <label class="block text-sm font-medium">Email
    <input name="email" type="email" required autocomplete="email" class="mt-1 h-11 w-full rounded-md border border-line bg-white px-3 text-base">
  </label>
  <label class="block text-sm font-medium">Phone
    <input name="phone" type="tel" required placeholder="0803 000 0000" class="mt-1 h-11 w-full rounded-md border border-line bg-white px-3 text-base">
  </label>

  <div class="rounded-md bg-mist p-4">
    <p class="text-sm text-muted">Your trip</p>
    <p data-sum="t1" class="font-semibold">Bus 06:00, ₦38,000 per seat</p>
    <p data-sum="t2" class="font-semibold">Bus 12:00, ₦42,000 per seat</p>
    <p data-sum="t3" class="font-semibold">Train 07:30, ₦14,000 per seat</p>
    <p data-sum="t4" class="font-semibold">Train 10:30, ₦16,000 per seat</p>
    <p data-sum="t5" class="font-semibold">Car 07:00, whole car ₦120,000</p>
    <p data-sum="t6" class="font-semibold">Car 13:00, whole car ₦135,000</p>
  </div>

  <button class="h-12 w-full rounded-md bg-signal text-lg font-bold text-ink hover:bg-signal-dark">Confirm booking</button>
  <p class="text-sm text-muted">Demo checkout: no real payment is taken.</p>
</div>
```
All six summary lines are in the page. CSS shows one:
```css
[data-sum], .carnote { display: none; }
main:has(#t1:checked) [data-sum=t1] { display: block; }
main:has(#t2:checked) [data-sum=t2] { display: block; }
main:has(#t3:checked) [data-sum=t3] { display: block; }
main:has(#t4:checked) [data-sum=t4] { display: block; }
main:has(#t5:checked) [data-sum=t5] { display: block; }
main:has(#t6:checked) [data-sum=t6] { display: block; }

main:has(#t5:checked, #t6:checked) .seatmap { display: none; }
main:has(#t5:checked, #t6:checked) .carnote { display: block; }
```
- `main:has(#t1:checked)` means "the `main` that contains a checked `#t1`". Choosing a trip changes what the summary shows, with no JS.
- Picking a car hides the seat map and shows the "cars are booked whole" note. The comma means "or".
- `required` fields stop submission until they are filled in. Use the right types (`email`, `tel`) so phones show the right keyboard.
- The text on the page says what the button does: the button is "Confirm booking", not "Pay", because nothing is paid.

### 2.6 Confirmation

```html
<section id="confirmed" class="msg mt-6 rounded-lg border-2 border-sign bg-white p-8 text-center">
  <span class="mx-auto grid size-14 place-items-center rounded-full bg-sign text-white"><i class="ic ic-check size-7" aria-hidden="true"></i></span>
  <h2 class="mt-4 font-display text-4xl font-extrabold">Booking confirmed</h2>
  <p class="mt-2 text-muted">Your Booking ID</p>
  <p class="font-display text-5xl font-extrabold tracking-wide">TX-48213</p>
  <p class="mx-auto mt-2 max-w-md text-muted">Keep it safe. You need it with your email to track this trip.</p>
  <a href="track.html#result" class="mt-6 inline-flex h-12 items-center rounded-md bg-signal px-6 text-lg font-bold text-ink hover:bg-signal-dark">Track this trip</a>
</section>
```
It's a `.msg`, so it's hidden until the form sends the page to `#confirmed`. Place it **after** the form. The ID `TX-48213` matches the demo on the Track page, so "Track this trip" works end to end.

### 2.7 Optional: seats left and a price total with counters

Counters can add and subtract fixed numbers, so you can do both:
```css
/* seats left: start from the free seats, subtract one per ticked seat */
.seatmap { counter-reset: seats left 28; }
.seat input:checked { counter-increment: seats left -1; }
.left::after { content: counter(left); }
```
```html
<p class="text-sm text-muted"><span class="left"></span> seats left</p>
```
For a total, the amount depends on the trip, so the increment goes in a per-trip rule:
```css
.seatmap { counter-reset: seats left 28 price; }
main:has(#t1:checked) .seat input:checked { counter-increment: seats 1 left -1 price 38000; }
main:has(#t2:checked) .seat input:checked { counter-increment: seats 1 left -1 price 42000; }
main:has(#t3:checked) .seat input:checked { counter-increment: seats 1 left -1 price 14000; }
main:has(#t4:checked) .seat input:checked { counter-increment: seats 1 left -1 price 16000; }
.total::after { content: "₦" counter(price); }
```
- Replace the plain `.seat input:checked { counter-increment: seats }` rule with these.
- `28` must equal the number of free seats you drew.
- **Scope:** `counter()` only works inside the `.seatmap` div and after the seats. Put the `.left` and `.total` lines there, after the seat rows, not in the passenger column on the right.
- **Limit:** CSS can't format numbers, so a total prints as `₦76000`, not `₦76,000`. You can accept that, or only show the per-seat price. Don't claim more than the page does.

### 2.8 Routes page check

- First load: trip 1 selected, green border, one summary line, seat map visible.
- Click a car: seat map hides, the cars note shows, the summary changes.
- Tick two seats: the counter says 2. Untick one: it says 1. Taken seats can't be ticked.
- Press Tab: every trip, chip and seat shows a visible ring.
- Submit with an empty name: the browser blocks it. Fill in everything: the confirmation shows.
- "Track this trip" opens the Track page with the card showing.
- 390px wide: cards stack, the form is one column, nothing scrolls sideways.

---

## Part 3. Last: link everything and push

- Header "Routes" and "Book a trip" go to `routes.html`. "Track trip" goes to `track.html`.
- Every page has the same footer, favicon, and `<title>`.
- Read all the text once for typos and for "Bus" on car cards.
- Commit and push, then check the Netlify link on your phone.
