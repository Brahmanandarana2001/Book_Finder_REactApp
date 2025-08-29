📚 Book Finder App
A modern React application that allows users to search for books using the Open Library API. Built with React, Tailwind CSS, and Vite.

https://img.shields.io/badge/React-18.2.0-blue
https://img.shields.io/badge/Tailwind-CSS-38B2AC
https://img.shields.io/badge/Vite-Build%2520Tool-646CFF
https://img.shields.io/badge/API-Open%2520Library-green

✨ Features
Advanced Search: Search books by title, author, or subject

Rich Book Details: View book covers, authors, publication years, and subjects

Responsive Design: Works perfectly on desktop, tablet, and mobile devices

Modern UI: Clean, intuitive interface with Tailwind CSS styling

Real-time Results: Instant search results from the Open Library database

Error Handling: Graceful error handling and loading states

🚀 Live Demo
Check out the live application: Book Finder App Live Demo

🖥️ Screenshots
https://via.placeholder.com/800x400/4F46E5/FFFFFF?text=Book+Finder+App
Main search interface with modern design

https://via.placeholder.com/800x400/4F46E5/FFFFFF?text=Search+Results
Search results display with book cards

🛠️ Tech Stack
Frontend Framework: React 18

Styling: Tailwind CSS

Build Tool: Vite

API: Open Library Search API

Package Manager: npm

Deployment: Netlify

📦 Installation
Prerequisites
Node.js 18+

npm or yarn

Steps
Clone the repository:

bash
git clone https://github.com/Brahmanandarana2001/Book_Finder_REactApp.git
Navigate to the project directory:

bash
cd Book_Finder_REactApp
Install dependencies:

bash
npm install
Start the development server:

bash
npm run dev
Open http://localhost:5173 in your browser

📖 How to Use
Search for Books: Enter a search term in the input field

Select Search Type: Choose to search by Title, Author, or Subject

Initiate Search: Click the Search button or press Enter

View Results: Browse through the returned books with cover images

Explore Details: See author information, publication year, and subjects

🏗️ Project Structure
text
src/
├── components/
│   ├── BookCard.jsx          # Individual book display component
│   ├── BookFinder.jsx        # Main application component
│   ├── BooksGrid.jsx         # Grid layout for search results
│   ├── ErrorBoundary.jsx     # Error handling component
│   └── SearchBar.jsx         # Search input and controls
├── hooks/
│   └── useBookSearch.js      # Custom hook for API calls
├── App.jsx                   # Root application component
├── main.jsx                  # Application entry point
└── index.css                 # Global styles with Tailwind
🌐 API Reference
This app uses the Open Library Search API which provides:

Book metadata (title, author, publish year, subjects)

Cover images through their Covers API

ISBN information

Example API calls:

javascript
// Search by title
https://openlibrary.org/search.json?title=harry+potter

// Search by author
https://openlibrary.org/search.json?author=j.k.+rowling

// Get book cover
https://covers.openlibrary.org/b/id/{cover_id}-M.jpg
🚀 Deployment
This application is deployed on CodeSandbox. To deploy your own version:

Fork this repository

Create a new sandbox on CodeSandbox

Import your forked repository

The application will build and deploy automatically

🧪 Available Scripts
In the project directory, you can run:

npm run dev
Runs the app in development mode on http://localhost:5173

npm run build
Builds the app for production to the dist folder

npm run preview
Previews the production build locally

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check issues page.

Fork the project

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.

🙏 Acknowledgments
Open Library for providing free book data

Tailwind CSS for the utility-first CSS framework

Vite for the fast build tool

React community for excellent documentation and resources

📧 Contact
Brahmanandarana - GitHub Profile

Project Link: https://github.com/Brahmanandarana2001/Book_Finder_REactApp
