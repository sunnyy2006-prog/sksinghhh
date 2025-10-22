# Santosh Kumar Singh - Portfolio Website

A modern, responsive portfolio website built with React and Tailwind CSS for Santosh Kumar Singh, Chief Life Insurance Advisor at LIC.

## Features

- **Hero Section**: Professional introduction with name, occupation, bio, and contact information
- **About Section**: Detailed personal and professional information with skills showcase
- **Projects Section**: Showcase of 6 key insurance-related projects and achievements
- **Contact Section**: Interactive contact form with multiple contact methods
- **Responsive Design**: Fully responsive layout that works on all devices
- **Smooth Animations**: Beautiful animations and transitions throughout the site
- **Modern UI**: Clean, professional design with Tailwind CSS

## Technologies Used

- React 18
- Tailwind CSS 3
- HTML5
- CSS3
- JavaScript (ES6+)

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone or download this repository
2. Navigate to the project directory:
   ```bash
   cd portfolio
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm start
   ```

5. Open your browser and visit `http://localhost:3000`

### Building for Production

To create a production build:

```bash
npm run build
```

This will create an optimized build in the `build` folder.

## Project Structure

```
portfolio/
├── public/
│   ├── index.html
│   └── manifest.json
├── src/
│   ├── components/
│   │   ├── Navigation.js
│   │   ├── Hero.js
│   │   ├── About.js
│   │   ├── Projects.js
│   │   └── Contact.js
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

## Customization

### Personal Information

To update personal information, edit the following files:
- `src/components/Hero.js` - Name, occupation, bio, and contact info
- `src/components/About.js` - Detailed about section and skills
- `src/components/Contact.js` - Contact information and form

### Styling

The website uses Tailwind CSS for styling. You can customize:
- Colors in `tailwind.config.js`
- Animations and transitions in component files
- Layout and spacing using Tailwind utility classes

### Projects

To update the projects section, modify the `projects` array in `src/components/Projects.js`.

## Contact Information

- **Name**: Santosh Kumar Singh
- **Occupation**: Chief Life Insurance Advisor
- **Company**: Life Insurance Corporation of India
- **Phone**: +91 7870790002, +91 9430662850
- **Email**: sksingh193853a@gmail.com

## License

This project is created for personal portfolio purposes.

## Support

For any questions or support, please contact Santosh Kumar Singh at sksingh193853a@gmail.com.

