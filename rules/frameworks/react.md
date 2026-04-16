# React Cursor Rules

## React 18+ Best Practices

- Prefer functional components over class components
- Use hooks for managing state and side effects
- Keep components small, reusable, and focused
- Avoid unnecessary re-renders by memoizing where needed
- Use proper key props when rendering lists

---

## Hooks Patterns

### useState

Good:
const [count, setCount] = useState(0);

Bad:
let count = 0;
count++;

---

### useEffect

Good:
useEffect(() => {
  fetchData();
}, []);

Bad:
useEffect(() => {
  fetchData();
});

---

### Custom Hook

Good:
function useFetch(url) {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData);
  }, [url]);

  return data;
}

---

## Component Structure

Functional Components (Preferred)

function Button({ label }) {
  return <button>{label}</button>;
}

Class Components (Avoid unless necessary)

class Button extends React.Component {
  render() {
    return <button>{this.props.label}</button>;
  }
}

---

## Props Typing (TypeScript)

Good:
type Props = {
  title: string;
};

function Header({ title }: Props) {
  return <h1>{title}</h1>;
}

Bad:
function Header(props: any) {
  return <h1>{props.title}</h1>;
}

---

## Common Pitfalls

Bad:
state.count = 1;

Good:
setCount(1);

---

Bad:
useEffect(() => {
  console.log(count);
}, []);

Good:
useEffect(() => {
  console.log(count);
}, [count]);

---

## Example .cursorrules Snippet

{
  "rules": [
    {
      "name": "react-best-practices",
      "description": "Follow React 18 best practices and hooks patterns",
      "patterns": ["*.jsx", "*.tsx"],
      "guidelines": [
        "Use functional components",
        "Use hooks properly",
        "Avoid unnecessary re-renders",
        "Type props using TypeScript"
      ]
    }
  ]
}