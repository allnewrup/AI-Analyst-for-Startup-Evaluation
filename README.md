# Venture Insights AI

Venture Insights AI is an AI-powered analyst platform designed to streamline the evaluation of startups for venture capitalists and investors. It provides a suite of tools to synthesize data, benchmark metrics, identify risks, and score growth potential, enabling data-driven investment decisions.

## Features

This application is built with Next.js, React, ShadCN UI, Tailwind CSS, and Genkit for AI functionalities.

The dashboard includes the following tools:

- **Synthesize Deal Notes**: Aggregates information from pitch decks, call transcripts, and founder updates to generate structured and concise deal notes.
- **Benchmark Startup Metrics**: Compares a startup's key performance indicators (KPIs) against industry benchmarks for its specific sector and funding stage.
- **Identify Potential Risks**: Automatically flags inconsistencies, inflated claims, and other potential red flags from various data sources to provide a clear risk assessment.
- **Summarize Growth Potential**: Delivers an AI-powered growth score and an investor-ready recommendation based on customizable criteria and weightings.

## Getting Started

To get started with development, you'll need to set up your environment and install the necessary dependencies.

### Prerequisites

- Node.js (v18 or later)
- npm or yarn

### Installation

1. Clone the repository (if you have one set up).
2. Install the dependencies:
   ```bash
   npm install
   ```

### Running the Development Server

To run the application in development mode, use the following command. This will start the Next.js development server, typically on port 9002.

```bash
npm run dev
```

The application also uses Genkit for its AI flows. To run the Genkit development server for testing and debugging flows, use:

```bash
npm run genkit:dev
```

Open [http://localhost:9002](http://localhost:9002) with your browser to see the result.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/)
- **UI Library**: [React](https://react.dev/)
- **AI/ML**: [Genkit](https://firebase.google.com/docs/genkit)
- **UI Components**: [ShadCN UI](https://ui.shadcn.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/guide/packages/lucide-react)
- **Forms**: [React Hook Form](https://react-hook-form.com/) & [Zod](https://zod.dev/)
