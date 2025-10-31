<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# AI Fitness Coach App

A modern, responsive web application for logging, tracking, and receiving personalized exercise routine recommendations, powered by an AI personal trainer.

View your app in AI Studio: https://ai.studio/apps/drive/1D3jA-CjqbV_63nb5F3ZsH79kx2B0uH2h

## Run Locally

**Prerequisites:** Node.js (v16 or higher)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env.local` file in the root directory:
   ```bash
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   You can get your Gemini API key from: https://makersuite.google.com/app/apikey

3. Run the app in development mode:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:3000`

## Build for Production

To build the app for production:

```bash
npm run build
```

This will create an optimized production build in the `dist` directory.

To preview the production build locally:

```bash
npm run preview
```

## Deployment

### Deploy to AI Studio

The app is configured to work with AI Studio. Simply upload your project files to AI Studio.

### Deploy to Other Platforms

For deploying to platforms like Vercel, Netlify, or similar:

1. Build the project: `npm run build`
2. Set the `GEMINI_API_KEY` environment variable in your hosting platform's dashboard
3. Deploy the `dist` folder

**Note:** Make sure to set the `GEMINI_API_KEY` environment variable in your hosting platform's environment variables configuration.

## Troubleshooting

### Common Issues

- **Missing CSS file**: The `index.css` file has been created and is included in the project.
- **API Key not working**: Ensure `GEMINI_API_KEY` is set in your `.env.local` file for development, or in your hosting platform's environment variables for production.
- **Import maps issues**: The import maps in `index.html` are configured for AI Studio compatibility. They should work correctly in both AI Studio and standard deployments.
