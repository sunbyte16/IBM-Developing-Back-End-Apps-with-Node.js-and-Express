
# Week 4 Peer-Graded Assignment Solutions

<p align="center">
	<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
	<img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
	<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</p>

---

## 📚 Assignment Overview

This folder contains all solutions for Week 4 of the IBM Developing Back-End Apps with Node.js and Express course. Each task is illustrated with screenshots and code samples for easy reference.

---

## � Tasks & Solutions

### 1. 📖 Book List Available
![1-getallbooks](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/c513eae5-3c5c-407e-b607-d3f39370c5dd)

### 2. � ISBN Based Book Retrieval
![2-gedetailsISBN](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/e1edb608-cb5f-4955-b750-245b9441a8bb)

### 3. 👨‍� Books by Author
![3-getbooksbyauthor](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/1056f36b-10b4-4a2e-9165-26d65ac5eec6)

### 4. � Books by Title
![4-getbooksbytitle](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/04bf7aa3-19c0-4ff3-93e9-cdee3caaef6d)

### 5. � Book Review
![5-getbookreview](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/03e38b15-4166-4c0c-9015-eb8289f3d38a)

### 6. 🆕 New User Registration
![6-register](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/07a8493e-fdf2-49d8-8099-8583550dab0a)

### 7. � User Login Page
![7-login](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/78bb01e6-a066-404c-baef-5c5faab74842)

### 8. ✏️ Modifying Book Review
![8-reviewadded](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/8e0af366-fe68-4ff4-b685-5d659d3202c2)

### 9. �️ Deleting Book Review
![9-deletereview](https://github.com/Uday-Pratap-hub/IBM-Developing-Back-End-Apps-with-Node.js-and-Express/assets/67860426/8fd948b3-2fc6-4e47-a326-056c79fdc026)

---

## 💻 Async API Endpoints

**Get All Books (Async):**
```js
public_users.get('/async', async function (req, res) {
	try {
		const bookList = await getBookListAsync('http://localhost:5000/');
		res.json(bookList);
	} catch (error) {
		console.error(error);
		res.status(500).json({ message: "Error retrieving book list" });
	}
});
```

**Get Book by ISBN (Async):**
```js
public_users.get('/async/isbn/:isbn', async function (req, res) {
	try {
		const requestedIsbn = req.params.isbn;
		const book = await getBookListAsync("http://localhost:5000/isbn/" + requestedIsbn);
		res.json(book);
	} catch (error) {
		console.error(error);
		res.status(500).json({ message: "Error retrieving book details" });
	}
});
```

**Get Books by Author (Async):**
```js
public_users.get('/async/author/:author', async function (req, res) {
	try {
		const requestedAuthor = req.params.author;
		const book = await getBookListAsync("http://localhost:5000/author/" + requestedAuthor);
		res.json(book);
	} catch (error) {
		console.error(error);
		res.status(500).json({ message: "Error retrieving book details" });
	}
});
```

**Get Books by Title (Async):**
```js
public_users.get('/async/title/:title', async function (req, res) {
	try {
		const requestedTitle = req.params.title;
		const book = await getBookListAsync("http://localhost:5000/title/" + requestedTitle);
		res.json(book);
	} catch (error) {
		console.error(error);
		res.status(500).json({ message: "Error retrieving book details" });
	}
});
```


---

## 🏆 Certification

Congratulations on completing the course! Enjoy your certification! ✅😇😎💯

---

## ❤️ Created By Sunil Sharma

<p align="center">
	<b>Crafted By <span style="color:red;">♥</span> by Sunil Sharma</b>
</p>

---


## 🔗 Connect with Me

- <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" /> [GitHub](https://github.com/sunbyte16)
- <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /> [LinkedIn](https://www.linkedin.com/in/sunil-kumar-bb88bb31a/)
- <img src="https://img.shields.io/badge/Portfolio-00C896?style=flat-square&logo=netlify&logoColor=white" /> [Portfolio](https://lively-dodol-cc397c.netlify.app)

---

## 📝 Final Project Review

Check out the final project implementation and review here:

👉 [expressBookReviews Final Project](https://github.com/sunbyte16/Assignment-portfolio/tree/main/expressBookReviews)
