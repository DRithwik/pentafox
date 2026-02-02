//1

async function getUsers(userIds) {
  const requests = userIds.map(id =>
    fetch(`/users/${id}`).then(res => res.json())
  );

  return Promise.all(requests);
}


//2

function buildTree(comments) {
  const map = {};
  const result = [];

  comments.forEach(comment => {
    map[comment.id] = { ...comment, children: [] };
  });

  comments.forEach(comment => {
    if (comment.parentId === null) {
      result.push(map[comment.id]);
    } else {
      map[comment.parentId].children.push(map[comment.id]);
    }
  });

  return result;
}

//3

const statusCount = orders.reduce((acc, order) => {
  acc[order.status] = (acc[order.status] || 0) + 1;
  return acc;
}, {});


//4

function App() {
  const [darkMode, setDarkMode] = useState(false);
  const darkModeRef = useRef(darkMode);

  useEffect(() => {
    darkModeRef.current = darkMode;
  }, [darkMode]);

  const handleStart = () => {
    setTimeout(() => {
      alert(`Dark Mode is: ${darkModeRef.current}`);
    }, 5000);
  };

  return (
    <div>
      <input
        type="checkbox"
        checked={darkMode}
        onChange={e => setDarkMode(e.target.checked)}
      />
      <button onClick={handleStart}>Start Timer</button>
    </div>
  );
}

//5

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  const fetchUser = useCallback(async () => {
    const res = await fetch(`/api/users/${userId}`);
    setUser(await res.json());
  }, [userId]);

  useEffect(() => {
    fetchUser();
  }, [fetchUser]);

  return <div>{user?.name}</div>;
}


//6

function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}


//7

useEffect(() => {
  let ignore = false;

  fetch(`/search?q=${query}`)
    .then(res => res.json())
    .then(data => {
      if (!ignore) {
        setResults(data);
      }
    });

  return () => {
    ignore = true;
  };
}, [query]);


//8 

const [todos, setTodos] = useState([
  { id: 1, text: "Walk dog" },
  { id: 2, text: "Buy milk" }
]);


{todos.map(todo => (
  <li key={todo.id}>
    <input defaultValue={todo.text} />
    <button onClick={() => removeTodo(todo.id)}>Delete</button>
  </li>
))}


//9

function App() {
  const [count, setCount] = useState(0);

  const items = useMemo(() => [{ id: 1, name: "A" }], []);

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>
      <BigList items={items} />
    </div>
  );
}


//10

async function getPostWithAuthor(postId) {
  const postRes = await fetch(`/posts/${postId}`);
  const post = await postRes.json();

  const userRes = await fetch(`/users/${post.authorId}`);
  const author = await userRes.json();

  return {
    ...post,
    author
  };
}

