# React Mini Context

A simple React project demonstrating how to use the **Context API** to manage user login state across components.

---

## 📂 Project Structure
```plaintext
src/
├─ components/
│  ├─ Login.jsx
│  ├─ Profile.jsx
│
├─ context/
│  ├─ UserContext.js
│  ├─ UserContextProvider.jsx
│
├─ App.js
├─ App.css

-> UserContext.js → creates and exports the context.

-> UserContextProvider.jsx → wraps children with the provider and manages user state.

-> Login.jsx → form to set username and password into context.

-> Profile.jsx → displays logged-in user or asks user to log in.

-> App.js → wraps everything inside UserContextProvider.

🚀 Getting Started
    Clone this repository and run the app locally:


    Copy code
    git clone https://github.com/PinakiRath/React-Mini-Context.git
    cd React-Mini-Context
    npm install
    npm start
    The app will be available at http://localhost:3000.

📝 Usage
    At first load, you’ll see:

    nginx
    Copy code
    Please Login
    Enter a username and password in the Login form and click Submit.
    The profile component will update to:


    Copy code
    Welcome <username>
🔑 Key Concepts
    Context API: Avoids prop drilling by making state available to any component in the tree.

     Provider & Consumer: UserContextProvider holds state, and child components (Login, Profile) consume it.

useContext Hook: Simplifies consuming context values.

📌 Possible Improvements
    Persist user info in localStorage so login survives a page refresh.

Replace the plain text password input with type="password".

    Add form validation (e.g., prevent empty username).

    Add a Logout button in Profile.

🛠 Tech Stack
    React 18

    JavaScript (ES6+)

    Context API

    Hooks (useState, useContext)