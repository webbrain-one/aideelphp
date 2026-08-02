

# AIDeelPHP Admin Panel

## Overview
AIDeelPHP is a modular, PHP-based admin dashboard designed to manage AI-powered content generation and chatbot systems. It provides a centralized interface to configure AI services, manage user-generated AI content, handle API credentials, and organize custom prompts and templates. This repository contains the administrative module component of a larger AI web application.

## Key Features
- **AI Chat Bots Management**: Create, categorize, and configure AI chatbots with custom roles, welcome messages, and prompts.
- **Content Tracking**: Monitor and manage AI-generated documents, images, and speeches with detailed metadata.
- **Template System**: Organize AI generation workflows using built-in and custom templates, grouped by categories.
- **API Key Management**: Securely store and manage API credentials for AI providers (e.g., Stable Diffusion, OpenAI) with balance tracking.
- **AJAX-Powered DataTables**: Fast, server-side sorting, searching, and pagination for all data grids.
- **Localization Ready**: Multi-language support with translation arrays and localized UI strings.
- **File Management**: Integrated file manager plugin for handling uploaded assets.

## Requirements
- PHP 7.4 or higher
- MySQL 5.7+ or MariaDB 10.3+
- Composer (for dependency management)
- Valid API keys for integrated AI services (Stable Diffusion, OpenAI, etc.)
- A valid purchase/license code for full feature access

## Installation
1. **Upload Files**: Place the repository contents into your server's `admin/` directory or the designated backend folder of your main application.
2. **Install Dependencies**: Run `composer install` in the project root to fetch required libraries (ORM, file manager, AI SDKs).
3. **Configure Environment**: Set up your database credentials, site URL, and language preferences in the main configuration file (e.g., `config.php` or `includes/config.php`).
4. **Database Setup**: Import the provided SQL schema (if distributed separately) or run the application's database initialization script.
5. **License Activation**: Log in to the admin panel and navigate to `Global Settings` to verify your purchase code. Unverified installations will restrict AJAX requests and core functionality.

## Usage
- Access the admin dashboard via `/admin/` (or your configured route).
- **API Keys**: Go to the `API Keys` section to add credentials for AI providers. Balances refresh automatically daily.
- **Chat Bots & Prompts**: Use the `AI Chat Bots` and `AI Chat Prompts` modules to define conversational agents and their behavioral prompts.
- **Templates**: Manage generation templates under `AI Templates` and `AI Custom Templates`. Assign categories to keep workflows organized.
- **Content Moderation**: Review user-generated AI outputs in `AI Documents`, `AI Images`, and `AI Speeches`. Use bulk selection to manage or delete records.
- All data tables support real-time search, column sorting, and drag-to-reorder functionality.

## Documentation
Official setup guides, configuration details, and developer documentation are available at:  
👉 [https://bylancer.com/docs/openai/introduction](https://bylancer.com/docs/openai/introduction)

## Important Notes
- This module is designed to work as part of a parent application. Standalone deployment may require additional routing and configuration adjustments.
- API balance tracking for certain providers is currently commented out pending official SDK updates. Enable manually if using updated libraries.
- A valid purchase code is required to unlock all admin features and remove initialization restrictions.
