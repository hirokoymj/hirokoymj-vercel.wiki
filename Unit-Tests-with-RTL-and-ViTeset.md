# React Testing Library (RTL) and ViTest

- [React Testing Library (RTL) and ViTest](#react-testing-library-rtl-and-vitest)
  - [Installation](#installation)
  - [Run Test](#run-test)
  - [Import](#import)
  - [Usage](#usage)
  - [Matchers](#matchers)
  - [Queries](#queries)
    - [example](#example)
  - [Async](#async)
  - [Events](#events)
  - [CI pipeline](#ci-pipeline)
    - [`npm ci`](#npm-ci)

**Summary**

```js
- import - vitest: `describe, it, expect, vi, beforeEach, afterEach`
- import - RTC: `render, screen, fireEvent, waitFor, renderHook, act`
- Usage - AAA: Query, Event, Expectation
- Query - `getBy**` (exist), `findBy**` (async)
- Event - `fireEvent.click(button)`
- Expectation - Matchers - `toBeInTheDocument(), toHaveLength(), toHaveClass()`
- CI pipeline - Install exact dependencies with `npm ci`, then run unit tests once and make a report.

describe('SimpleForm', () => {
  render(<SimpleForm />);
  //Arrange
  const button = screen.getByRole('button', { nasme: /submit/i });
  //Act
  fireEvent.click(button);
  //Assert
  expect(await screen.findByText(/successfully submitted/i),).toBeInTheDocument();
});
```

## Installation

- https://testing-library.com/docs/react-testing-library/intro
  `npm install --save-dev @testing-library/react @testing-library/dom`
- https://vitest.dev/guide/#adding-vitest-to-your-project
  `npm install -D vitest`

## Run Test

- `npm test -- run src/components/FlightBoard.test.jsx`
- `npm run test`

## Import

- `import { render, screen, fireEvent, waitFor, renderHook, act} from '@testing-library/react'`
- `import {describe, it, expect, vi, beforeEach, afterEach } from 'vitest'`

## Usage

- `Arrange (queries)` -> `Act (events)` -> `Assert (expectations)`

```js
describe('SimpleForm', () => {
  render(<SimpleForm />);
  //Arrange
  const button = screen.getByRole('button', { nasme: /submit/i });
  //Act
  fireEvent.click(button);
  //Assert
  expect(await screen.findByText(/successfully submitted/i),).toBeInTheDocument();
});
```

## Matchers

```js
expect(element).toBeInTheDocument();
expect(element).not.toBeInTheDocument();
expect(items).toHaveLength(3);
expect(element).toHaveClass('background--active');
expect(element).toHaveStyle('text-decoration: line-through');
expect(checkbox).toBeChecked();
expect(button).toBeDisabled();
expect(input).toHaveValue('Walk the dog');
expect(img).toHaveAttribute('alt', 'dog1');
```

## Queries

- https://testing-library.com/docs/react-testing-library/cheatsheet#queries
- Query elements the way a real user finds them!!
- accessible name comes from → <label> text or aria-label, NOT → name="" or value="" or id=""

```js
screen.getByRole('button', { name: /add/i }); // <button>Add</button>
screen.findByText(/successfully submitted/i); //Async;
```

| Query      | Purpose       |
| ---------- | ------------- |
| `getBy*`   | exists        |
| `findBy*`  | Aync          |
| `queryBy*` | may not exist |

| HTML                         | role       |
| ---------------------------- | ---------- |
| `<button>`                   | 'button'   |
| `<input type="text">`        | 'textbox'  |
| `<input type="checkbox">`    | 'checkbox' |
| `<input type="radio">`       | 'radio'    |
| `<select>`                   | 'combobox' |
| `<img>`                      | 'img'      |
| `<section aria-label="...">` | 'region'   |
| `<ul> / <ol>`                | 'list'     |
| `<li>`                       | 'listitem' |
| `<h1> ~ <h6>`                | 'heading'  |
| `<a href="...">`             | 'link'     |

### example

```js
<label>First Name</label>
<input type="text" name="firstName" />
✅ screen.getByRole('textbox', { name: /first name/i })

===
<img src="dog1.jpg" alt="dog1" />
✅ screen.getByRole("img", {name: /dog1/i})


<label>Hobby<select></select></label>
const dropdown = screen.getByRole('combobox', {
  name: /hobby/i,
});

===
<label><input type="checkbox" name="tennis" value="tennis">Tennis</label>
<label><input type="checkbox" name="golf" value="golf">Golf</label>
✅ getByRole('checkbox', { name: /golf/i })

===
<label><input type="radio" name="gender" value="women">women</label>
<label><input type="radio" name="gender" value="men">man</label>
✅ getByRole('radio', { name: /women/i })

===Async
✅ await screen.findByText(/successfully submitted/i),
```

## Async

- https://testing-library.com/docs/react-testing-library/cheatsheet#async
- `getBy*` → immediate (sync)
- `findBy*` → wait for UI (async)
- `waitFor` → wait for state change

```js
describe("", () => {
	it("", async() => {await ...})
})
// getByText is sync
await waitFor(() => {
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
});
//findByText is asyn
expect(await screen.findByText(/loading/i)).toBeInTheDocument();

```

## Events

- Query -> Event

```js
const emailInput = screen.getByRole('textbox', { name: /email/i });
fireEvent.change(emailInput, { target: { value: 'test@test.com' } });

const addButton = screen.getByRole('button', { name: /add/i });
fireEvent.click(addButton);

const dropdown = screen.getByRole('combobox', { name: /hobby/i });
fireEvent.change(dropdown, { target: { value: 'electronics' } });

const checkbox = screen.getByRole('checkbox', { name: /golf/i });
fireEvent.click(checkbox);

const radioMen = screen.getByRole('radio', { name: /men/i });
fireEvent.click(radioMen);
```

- https://testing-library.com/docs/react-testing-library/cheatsheet#events

## CI pipeline

### `npm ci`

- `npm ci` is a built-in npm command
- it's not defined in package.json scripts, it's part of npm itself.
- Installs all dependencies from `package-lock.json` exactly.
- [test.yml](.github/workflows/test.yml)
- npm run test → runs vitest in watch mode (waits for file changes, runs forever) — not suitable for CI
- npm run test:coverage → runs vitest run --coverage in one-shot mode (runs once and exits) — perfect for CI
- The CI pipeline installs exact dependencies with npm ci, then runs all unit tests once and generates a coverage report with npm run test:coverage.
