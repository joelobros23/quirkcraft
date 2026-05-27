# QuirkCraft - TKO1D4T

![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MIT License](https://img.shields.io/badge/License-MIT-green.svg)
![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)
![Test Coverage](https://img.shields.io/badge/Coverage-100%25-brightgreen.svg)
![Contributors](https://img.shields.io/github/contributors/your-github-username/quirkcraft-tko1d4t.svg)

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [What is QuirkCraft?](#what-is-quirkcraft)
    *   [The Story Behind TKO1D4T](#the-story-behind-tko1d4t)
    *   [Vision and Mission](#vision-and-mission)
    *   [Why Ruby on Rails?](#why-ruby-on-rails)
*   [Key Features](#key-features)
*   [Technical Stack](#technical-stack)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Environment Variables](#environment-variables)
    *   [Database Setup](#database-setup)
    *   [Starting the Server](#starting-the-server)
    *   [Running Background Jobs (Optional)](#running-background-jobs-optional)
*   [Running Tests](#running-tests)
*   [Code Style and Linting](#code-style-and-linting)
*   [Deployment](#deployment)
*   [Roadmap and Future Enhancements](#roadmap-and-future-enhancements)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Code of Conduct](#code-of-conduct)
*   [Support](#support)
*   [License](#license)
*   [Acknowledgments](#acknowledgments)
*   [Contact](#contact)

---

## About the Project

Welcome to QuirkCraft - TKO1D4T! This isn't just another web application; it's a vibrant digital atelier where the peculiar meets the practical, where imagination finds its tangible form, and where every "quirk" is celebrated.

### What is QuirkCraft?

QuirkCraft is a dynamic and engaging community platform dedicated to showcasing, sharing, and discovering unique, handcrafted, or digitally created "quirks." Think of it as a social network for the delightfully unusual, the wonderfully eccentric, and the meticulously crafted. Whether you've knitted a scarf for a gnome, sculpted a teapot that sings opera, coded a calculator that only calculates prime numbers, or painted a portrait of a potato, QuirkCraft is your stage.

Users can:
*   **Showcase their Quirks:** Upload images, videos, and detailed descriptions of their creations.
*   **Explore and Discover:** Browse an endless feed of intriguing projects, filtered by categories, tags, or trending status.
*   **Interact and Engage:** Leave comments, give "Spark" reactions (our unique take on likes), and follow their favorite crafters.
*   **Build a Portfolio:** Create a personalized profile highlighting all their amazing quirks and connect with a like-minded community.
*   **Learn and Be Inspired:** Find inspiration for their next project or even tutorials from fellow Quirky Crafters.

Our mission is to foster a global community that values originality, craftsmanship, and the sheer joy of creating something truly unique, no matter how whimsical or niche.

### The Story Behind TKO1D4T

"TKO1D4T" is more than just an alphanumeric string; it's our internal project code, a cheeky nod to our origins. It stands for "**T**he **K**ind **O**f **1**-**D**ay, **4**-**T**eam project that escalated." What began as a rapid prototyping challenge to build a "unique content sharing platform" quickly blossomed into QuirkCraft, a passion project meticulously refined over countless sprints. It reminds us of our agile roots and the boundless potential that emerges when a diverse team tackles an audacious idea. This specific iteration, TKO1D4T, represents a significant milestone in stability, feature richness, and user experience.

### Vision and Mission

*   **Vision:** To be the world's leading digital sanctuary for eccentric creators and their extraordinary crafts, inspiring a new wave of innovation and appreciation for the unique.
*   **Mission:** To provide an intuitive, beautiful, and secure platform where creators can effortlessly share their "quirks," connect with a supportive community, and discover endless inspiration. We strive to cultivate an environment that champions individuality, creativity, and the joy of making.

### Why Ruby on Rails?

QuirkCraft is built on the robust and elegant foundation of Ruby on Rails. We chose Rails for its:
*   **Developer Productivity:** Rapid development cycles allowed us to bring QuirkCraft from concept to a feature-rich application in record time.
*   **Convention over Configuration:** This principle keeps our codebase clean, maintainable, and easy for new contributors to jump into.
*   **Security:** Rails' built-in security features provide a strong defense against common web vulnerabilities, ensuring a safe environment for our users.
*   **Vibrant Ecosystem:** Access to a vast array of high-quality gems (libraries) that accelerate development and provide battle-tested solutions for common web challenges.
*   **Scalability:** Rails is perfectly capable of scaling to handle a growing user base and increasing content load, ensuring QuirkCraft can grow with its community.

---

## Key Features

QuirkCraft - TKO1D4T comes packed with a delightful array of features designed to enhance the user experience and celebrate creativity:

*   **Robust User Authentication & Authorization:**
    *   **Devise-powered:** Secure and comprehensive user registration, login, password recovery, and email confirmation.
    *   **Pundit for Authorization:** Fine-grained control over what users can do (e.g., only the creator can edit/delete their quirk).
    *   **Role-Based Access Control:** Separate roles for `users` and `administrators` with distinct permissions and an exclusive admin dashboard.

*   **Quirk Management (CRUD):**
    *   **Create Quirks:** Intuitive forms for users to upload new "quirks" with titles, detailed descriptions, categories, and tags.
    *   **Rich Media Uploads:** Support for multiple image and video attachments per quirk using Active Storage, seamlessly integrating with cloud storage (e.g., AWS S3).
    *   **Edit/Update Quirks:** Authors can modify their quirk details, update media, and refine their presentations.
    *   **Delete Quirks:** Secure deletion functionality, with confirmation steps to prevent accidental data loss.

*   **Dynamic Content Discovery:**
    *   **Categorization & Tagging:** Users can categorize their quirks (e.g., "Digital Art," "Fiber Crafts," "Engineering Marvels") and add descriptive tags for enhanced discoverability.
    *   **Advanced Search Functionality:** Powerful search capabilities across quirk titles, descriptions, and user profiles.
    *   **Trending & Featured Quirks:** Algorithms to highlight popular and editor-curated content, ensuring fresh discoveries.
    *   **Personalized Feeds:** Future enhancement to offer feeds tailored to user interests and following.

*   **Community Interaction:**
    *   **Comments & Replies:** Engage with creators and other users through a threaded commenting system.
    *   **"Spark" Reactions:** A unique "Spark" button to show appreciation for quirks (similar to likes), fostering positive engagement.
    *   **Follow System:** Users can follow their favorite creators to stay updated on their latest quirks.
    *   **Notifications:** Real-time (or near real-time) notifications for new comments, sparks, and follows (e.g., via Action Cable or background jobs).

*   **User Profiles & Portfolios:**
    *   **Personalized Profiles:** Each user gets a dedicated profile page showcasing all their uploaded quirks, followed creators, and engagement statistics.
    *   **Avatar Uploads:** Users can personalize their profiles with custom avatars.
    *   **Bio & Social Links:** Options to add a personal bio and links to social media or personal websites.

*   **Responsive and Modern UI/UX:**
    *   **Mobile-First Design:** Crafted with a responsive approach using Tailwind CSS, ensuring a seamless experience across all devices (desktops, tablets, and smartphones).
    *   **Intuitive Navigation:** Clean and user-friendly interface for easy browsing and content creation.
    *   **Stimulus.js Enhancements:** Light-weight JavaScript sprinkle for interactive UI elements without the overhead of a full frontend framework.

*   **Administrator Dashboard:**
    *   **Comprehensive Management:** Admins have full control over users, quirks, categories, and reported content.
    *   **Content Moderation:** Tools to review, approve, or remove inappropriate content.
    *   **User Management:** Ability to manage user roles, suspend accounts, or reset passwords.

*   **Background Processing with Sidekiq:**
    *   Efficient handling of long-running tasks like image processing, email delivery, and notification generation, keeping the main application responsive.

*   **Secure & Scalable Architecture:**
    *   Built with PostgreSQL for robust data storage.
    *   Uses Redis for caching and Sidekiq job queues, enhancing performance and scalability.
    *   Comprehensive test suite with RSpec and Capybara to ensure stability and prevent regressions.

---

## Technical Stack

QuirkCraft - TKO1D4T is built upon a modern and robust technical foundation:

*   **Backend:**
    *   **Ruby:** `3.2.2`
    *   **Ruby on Rails:** `7.1.3`
    *   **Database:** PostgreSQL `15.x`
    *   **Authentication:** Devise
    *   **Authorization:** Pundit
    *   **Background Jobs:** Sidekiq (with Redis)
    *   **File Storage:** Active Storage (configured for local development, easily switchable to AWS S3, Google Cloud Storage, or Azure Storage for production)
    *   **Caching:** Redis (leveraged by Rails caching and Sidekiq)
    *   **Image Processing:** ImageMagick (via `mini_magick` gem)
    *   **HTML Sanitization:** Loofah (used by `rails-html-sanitizer` to prevent XSS)
    *   **Pagination:** Kaminari
    *   **Environment Variables:** Dotenv-Rails

*   **Frontend:**
    *   **HTML:** ERB Templates
    *   **CSS Framework:** Tailwind CSS `3.x`
    *   **JavaScript:** Vanilla JS with Stimulus.js `3.x`
    *   **Asset Bundling:** esbuild (default for Rails 7)
    *   **Icons:** Heroicons

*   **Testing:**
    *   **Testing Framework:** RSpec
    *   **Feature Testing:** Capybara
    *   **Factory Data:** FactoryBot
    *   **Mocking/Stubbing:** Webmock, VCR (for external API interactions if any are added)
    *   **Code Coverage:** SimpleCov

*   **Development Tools:**
    *   **Package Manager:** Bundler (for Ruby), Yarn (for JavaScript)
    *   **Code Formatter/Linter:** RuboCop
    *   **Version Control:** Git

---

## Getting Started

Follow these instructions to get a copy of QuirkCraft - TKO1D4T up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` (or compatible, check `.ruby-version` file). We recommend using `rvm` or `rbenv` for Ruby version management.
*   **Bundler:** A Ruby gem for managing project dependencies.
    ```bash
    gem install bundler
    ```
*   **PostgreSQL:** A powerful, open-source object-relational database system. Ensure it's running.
    *   **macOS:** `brew install postgresql`
    *   **Ubuntu/Debian:** `sudo apt-get update && sudo apt-get install postgresql postgresql-contrib`
    *   **Windows:** Download the installer from the [official PostgreSQL website](https://www.postgresql.org/download/windows/).
*   **Node.js & Yarn (or npm):** Required for compiling frontend assets.
    *   **Node.js:** `18.x` or higher.
    *   **Yarn:** `npm install --global yarn` (if you prefer Yarn over npm).
*   **ImageMagick:** Required for Active Storage image processing.
    *   **macOS:** `brew install imagemagick`
    *   **Ubuntu/Debian:** `sudo apt-get update && sudo apt-get install imagemagick libvips`

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-github-username/quirkcraft-tko1d4t.git
    cd quirkcraft-tko1d4t
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install # or npm install
    ```

### Environment Variables

QuirkCraft utilizes environment variables for sensitive information and configuration.
Create a `.env` file in the root directory of the project. A `.env.example` is provided as a guide.

```bash
# .env file example

# Database Configuration (if not using defaults)
# DATABASE_URL=postgres://user:password@host:port/database_name

# Secret Key Base for Rails
# GENERATE WITH: rake secret
RAILS_MASTER_KEY=<your_rails_master_key> # You can find this in config/credentials.yml.enc, it's used to decrypt.
SECRET_KEY_BASE=<a_long_random_string> # Generate with 'rake secret' or 'rails secret'

# Active Storage Configuration (for production, e.g., AWS S3)
# If using S3:
# AWS_ACCESS_KEY_ID=your_access_key_id
# AWS_SECRET_ACCESS_KEY=your_secret_access_key
# AWS_REGION=your_aws_region
# AWS_BUCKET_NAME=your_s3_bucket_name

# Mailer Configuration (for Devise emails, e.g., SendGrid, Mailgun)
# DOMAIN_NAME=localhost:3000 # Your application's domain
# MAILER_SENDER_EMAIL=noreply@example.com
# MAILER_DELIVERY_METHOD=smtp
# SMTP_ADDRESS=smtp.sendgrid.net
# SMTP_PORT=587
# SMTP_USERNAME=apikey
# SMTP_PASSWORD=YOUR_SENDGRID_API_KEY
# SMTP_AUTHENTICATION=plain
# SMTP_ENABLE_STARTTLS_AUTO=true

# Redis Configuration (for Sidekiq and Caching)
# REDIS_URL=redis://localhost:6379/1
```
For `RAILS_MASTER_KEY`, if you don't have one, Rails 7 typically generates `config/credentials.yml.enc`. When Rails prompts for a key during setup, it will be stored there. The `RAILS_MASTER_KEY` environment variable is used to decrypt this file in production. For development, `config/database.yml` usually suffices without needing credentials encryption for database access. If you're encountering issues, ensure `config/database.yml` is correctly configured for your local PostgreSQL setup.

### Database Setup

1.  **Create the database:**
    ```bash
    rails db:create
    ```
2.  **Run migrations:**
    ```bash
    rails db:migrate
    ```
3.  **Seed the database (optional, for demo data):**
    ```bash
    rails db:seed
    ```
    *(The `db:seed` task might create an initial admin user with credentials like `admin@example.com` / `password`. Check `db/seeds.rb` for details.)*

### Starting the Server

1.  **Start the Rails web server:**
    ```bash
    rails s
    ```
    The application will typically be available at `http://localhost:3000`.

2.  **Open your browser** and navigate to `http://localhost:3000` to see QuirkCraft in action!

### Running Background Jobs (Optional)

If you have features that rely on background jobs (like email sending, image processing, notifications), you'll need to start a Sidekiq worker process.

1.  **Ensure Redis is running:**
    *   **macOS:** `brew services start redis`
    *   **Ubuntu/Debian:** `sudo systemctl start redis-server`
    *   **Windows:** Start the Redis server through its installed service or executable.

2.  **Start the Sidekiq worker:**
    ```bash
    bundle exec sidekiq
    ```
    You can also access the Sidekiq dashboard at `http://localhost:3000/sidekiq` (if authenticated as an admin).

---

## Running Tests

A comprehensive test suite is crucial for maintaining the quality and stability of QuirkCraft. We use RSpec for our testing framework.

1.  **Ensure your test database is set up:**
    ```bash
    rails db:create RAILS_ENV=test
    rails db:migrate RAILS_ENV=test
    ```

2.  **Run all tests:**
    ```bash
    bundle exec rspec
    ```

3.  **Run specific tests:**
    To run tests for a specific file:
    ```bash
    bundle exec rspec spec/models/quirk_spec.rb
    ```
    To run tests in a specific directory:
    ```bash
    bundle exec rspec spec/controllers/
    ```

4.  **View test coverage:**
    After running tests, if SimpleCov is configured, an HTML report will be generated in `coverage/index.html`. Open this file in your browser to see a detailed breakdown of code coverage.

We strive for 100% test coverage and encourage contributors to write tests for all new features and bug fixes.

---

## Code Style and Linting

To maintain a consistent and readable codebase, QuirkCraft adheres to specific code style guidelines enforced by RuboCop.

*   **Run RuboCop:**
    ```bash
    bundle exec rubocop
    ```
*   **Auto-correct offenses (use with caution and review changes):**
    ```bash
    bundle exec rubocop -A
    ```

Please ensure your code passes RuboCop checks before submitting a pull request.

---

## Deployment

QuirkCraft - TKO1D4T is designed for easy deployment to various cloud platforms.

*   **Heroku:** The application is configured to be Heroku-ready, with `Procfile`, `Gemfile`, and `database.yml` adjustments.
    ```bash
    heroku create my-quirkcraft-app --buildpack heroku/ruby
    heroku addons:create heroku-postgresql:hobby-dev
    heroku addons:create heroku-redis:hobby-dev
    heroku config:set RAILS_MASTER_KEY=$(cat config/credentials.yml.enc | grep 'production:' -A 1 | tail -n 1 | awk '{print $2}') # or set it directly
    heroku config:set SECRET_KEY_BASE=$(rails secret)
    git push heroku main
    heroku run rails db:migrate
    heroku run rails db:seed # Optional
    heroku open
    ```
*   **Other Platforms (AWS, DigitalOcean, Render, etc.):** The standard Rails deployment process can be followed, ensuring proper configuration for PostgreSQL, Redis, Active Storage (S3/GCS), and environment variables.

---

## Roadmap and Future Enhancements

We have an exciting vision for QuirkCraft! Here are some features and improvements we're actively planning or considering:

*   **Advanced Personalization:**
    *   AI-powered content recommendations based on user interaction and viewing history.
    *   Curated feeds for specific interests.
*   **Direct Messaging:** Allow users to communicate privately.
*   **Live Workshops/Streams:** Enable creators to host live sessions to teach a craft or showcase their process.
*   **Marketplace Integration (Optional):** A secure way for creators to sell their quirks directly through the platform.
*   **Enhanced Media Capabilities:**
    *   3D model viewer integration.
    *   Interactive presentations for quirks (e.g., step-by-step guides).
*   **Gamification:** Badges, leaderboards, and challenges to encourage engagement and creativity.
*   **Internationalization (I18n):** Support for multiple languages to reach a global audience.
*   **Performance Optimizations:** Continuous efforts to improve load times, database queries, and overall responsiveness.
*   **Accessibility Improvements:** Ensuring QuirkCraft is usable by everyone, regardless of ability.
*   **API for Mobile Apps:** Develop a RESTful API to support future native mobile applications.
*   **Enhanced Analytics:** Provide creators with insights into their quirk's performance and audience engagement.

We are always open to new ideas and feedback from the community!

---

## Contributing

We welcome contributions from everyone! Whether you're fixing a bug, adding a new feature, improving documentation, or refining the UI, your efforts help make QuirkCraft - TKO1D4T better.

### How to Contribute

1.  **Fork the repository:** Start by forking `https://github.com/your-github-username/quirkcraft-tko1d4t` to your own GitHub account.
2.  **Clone your fork:**
    ```bash
    git clone https://github.com/your-github-username/quirkcraft-tko1d4t.git
    cd quirkcraft-tko1d4t
    ```
3.  **Create a new branch:** Choose a descriptive name for your branch (e.g., `feature/add-dark-mode`, `fix/login-bug`).
    ```bash
    git checkout -b feature/your-feature-name
    ```
4.  **Set up the project:** Follow the [Installation](#installation) steps.
5.  **Make your changes:** Implement your feature or fix.
    *   Ensure you write **tests** for your changes.
    *   Run `bundle exec rspec` to ensure all tests pass.
    *   Run `bundle exec rubocop` to check for code style issues, and fix any reported offenses.
6.  **Commit your changes:** Write clear, concise commit messages that explain *what* you did and *why*.
    ```bash
    git commit -m "feat: Add dark mode toggle to user settings"
    ```
7.  **Push to your fork:**
    ```bash
    git push origin feature/your-feature-name
    ```
8.  **Create a Pull Request:** Go to your forked repository on GitHub and open a Pull Request to the `main` branch of the original `quirkcraft-tko1d4t` repository.
    *   Provide a detailed description of your changes in the PR description.
    *   Reference any related issues.

### Code of Conduct

To ensure a welcoming and inclusive environment, please review and adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). We expect all contributors to follow these guidelines.

---

## Support

Having trouble with QuirkCraft - TKO1D4T? We're here to help!

*   **Issues:** The best way to get support for bugs, feature requests, or general questions is to open an issue on our GitHub repository: [GitHub Issues](https://github.com/your-github-username/quirkcraft-tko1d4t/issues)
*   **Documentation:** Refer to this README and future dedicated documentation for common setup and usage questions.
*   **Community:** For discussions and community support, consider joining our (future) Discord server or forum.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.

The MIT License is a permissive free software license, meaning you are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, and to permit persons to whom the software is furnished to do so, subject to the conditions that the above copyright notice and this permission notice be included in all copies or substantial portions of the Software.

---

## Acknowledgments

QuirkCraft - TKO1D4T stands on the shoulders of giants and benefits immensely from the open-source community. We extend our sincere gratitude to:

*   The Ruby community and the creators of the Ruby language.
*   The Ruby on Rails core team and contributors for building such an incredible framework.
*   All the maintainers of the fantastic gems and libraries we use (Devise, Pundit, Sidekiq, Tailwind CSS, Stimulus.js, RSpec, etc.).
*   Our early testers and feedback providers who helped shape QuirkCraft.
*   Every developer who contributes to open source, making projects like this possible.

---

## Contact

Have questions, feedback, or just want to chat about quirky crafts? Feel free to reach out!

*   **Project Maintainer:** [Your Name / Team Name]
*   **GitHub:** [your-github-username](https://github.com/your-github-username)
*   **Email:** [your.email@example.com](mailto:your.email@example.com)
*   **Website (if any):** [https://www.your-website.com](https://www.your-website.com)

Thank you for exploring QuirkCraft - TKO1D4T. We hope you enjoy it as much as we enjoyed building it! Now go forth and craft your quirks!