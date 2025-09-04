# React Context Login Example

A simple React project demonstrating how to use the **Context API** to share user login state across components.

---

## 📂 Project Structure
src/
├─ components/
│ ├─ Login.jsx
│ ├─ Profile.jsx
│
├─ context/
│ ├─ UserContext.js
│ ├─ UserContextProvider.jsx
│
├─ App.js
├─ App.css

- **UserContext.js** → creates the React context.  
- **UserContextProvider.jsx** → provides user state to all child components.  
- **Login.jsx** → form to set username and password into context.  
- **Profile.jsx** → displays logged-in user or asks user to log in.  
- **App.js** → wraps everything inside `UserContextProvider`.
