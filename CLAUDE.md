# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI-powered text summarization web service built with Ruby on Rails, similar to TLDRThis. The service allows users to summarize long-form content from URLs, text input, or file uploads.

## Tech Stack

- **Backend**: Ruby on Rails 7.x
- **Frontend**: Hotwire (Turbo + Stimulus) 
- **Database**: PostgreSQL
- **Background Jobs**: Sidekiq + Redis
- **AI Integration**: OpenAI API / Anthropic Claude API
- **Deployment**: GitHub Actions
- **Testing**: RSpec + Capybara
- **Code Quality**: RuboCop + Brakeman

## Development Commands

```bash
# Setup
bundle install
rails db:create db:migrate db:seed
yarn install

# Development server
bin/dev  # Runs Rails + Webpack + Tailwind

# Testing
bundle exec rspec                    # Run all tests
bundle exec rspec spec/models        # Run model tests
bundle exec rspec spec/features      # Run feature tests
bundle exec rspec path/to/spec.rb:42 # Run specific test

# Code quality
bundle exec rubocop                  # Lint code
bundle exec rubocop -a              # Auto-fix issues
bundle exec brakeman                # Security scan

# Database
rails db:migrate                    # Run migrations
rails db:rollback                   # Rollback last migration
rails db:seed                       # Seed database
rails c                             # Rails console

# Background jobs
bundle exec sidekiq                 # Start Sidekiq worker
```

## Architecture Overview

### Core Models
- **User**: Authentication, subscription management
- **Summary**: Stores generated summaries with metadata
- **Document**: Handles various input types (URL, text, file)
- **Subscription**: Manages user plans and limits

### Key Services
- **SummarizationService**: Orchestrates the summarization process
- **ScraperService**: Extracts clean text from URLs
- **AIService**: Interfaces with AI APIs for summarization
- **DocumentParserService**: Handles file parsing (PDF, DOC, etc.)
- **BillingService**: Manages subscriptions and payments

### Background Jobs
- **SummarizeJob**: Async summary generation
- **DocumentProcessJob**: File parsing and extraction
- **AnalyticsJob**: Usage tracking and reporting
- **EmailJob**: Transactional emails

### API Structure
```
app/
├── controllers/
│   ├── api/
│   │   └── v1/
│   │       ├── summaries_controller.rb
│   │       └── documents_controller.rb
│   ├── summaries_controller.rb
│   └── subscriptions_controller.rb
├── models/
├── services/
│   ├── summarization_service.rb
│   ├── scraper_service.rb
│   ├── ai_service.rb
│   └── document_parser_service.rb
├── jobs/
└── views/
    └── summaries/
        ├── new.html.erb
        ├── show.html.erb
        └── _form.html.erb
```

## Key Implementation Patterns

### 1. Service Objects
Use service objects for complex business logic:
```ruby
class SummarizationService
  def initialize(document)
    @document = document
  end

  def perform
    content = extract_content
    summary = generate_summary(content)
    save_summary(summary)
  end
end
```

### 2. Background Processing
Heavy operations should be processed asynchronously:
```ruby
class SummariesController < ApplicationController
  def create
    @document = Document.create!(document_params)
    SummarizeJob.perform_later(@document)
    redirect_to @document, notice: 'Processing...'
  end
end
```

### 3. API Rate Limiting
Implement rate limiting for AI API calls:
```ruby
class AIService
  include Throttleable
  
  throttle :summarize, limit: 100, period: 1.hour
end
```

### 4. Turbo Streams
Use Turbo Streams for real-time updates:
```erb
<%= turbo_stream_from @summary %>
<div id="<%= dom_id(@summary) %>">
  <%= render @summary %>
</div>
```

## Environment Variables

```bash
# .env.example
DATABASE_URL=postgresql://localhost/tldr_development
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=your_api_key
STRIPE_PUBLISHABLE_KEY=your_key
STRIPE_SECRET_KEY=your_key
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_key
```

## Testing Guidelines

1. Write request specs for all endpoints
2. Use factories (FactoryBot) for test data
3. Mock external API calls in tests
4. Test background jobs with `perform_enqueued_jobs`
5. Maintain >80% code coverage

## Deployment Checklist

1. Run tests: `bundle exec rspec`
2. Check security: `bundle exec brakeman`
3. Lint code: `bundle exec rubocop`
4. Update migrations: `rails db:migrate`
5. Precompile assets: `rails assets:precompile`
6. Push to GitHub: `git push origin main`
7. GitHub Actions will handle deployment

## Performance Considerations

1. Cache AI responses to reduce API costs
2. Use database indexes on frequently queried columns
3. Implement pagination for summary lists
4. Use CDN for static assets
5. Background process all heavy operations

## Security Best Practices

1. Sanitize all user input
2. Use strong parameters in controllers
3. Implement CSRF protection
4. Store sensitive data in credentials
5. Regular dependency updates
6. SQL injection prevention via Active Record

## Common Gotchas

1. AI API rate limits - implement exponential backoff
2. File upload size limits - use direct uploads to S3
3. Webscraping blocks - rotate user agents
4. Memory issues with large files - stream processing
5. Subscription edge cases - thorough testing needed

## Monitoring

- APM: New Relic or Datadog
- Error tracking: Sentry or Rollbar
- Logs: Rails logger + CloudWatch
- Uptime: Pingdom or UptimeRobot

## Database Schema Key Points

- Use UUID primary keys for better scaling
- Add indexes on foreign keys and queried columns
- Implement soft deletes for user data
- Use JSONB for flexible metadata storage