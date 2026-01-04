# Wish Korun - Project TODO

## Authentication & User Management
- [x] User sign up functionality (via Manus OAuth)
- [x] User sign in functionality (via Manus OAuth)
- [x] Protected routes for authenticated users

## Database Schema
- [x] Users table (already exists, may need extensions)
- [x] Occasions table (predefined + custom occasions)
- [x] Wishes table (generated wishes history)
- [x] Favorites table (saved favorite wishes)

## DeepSeek API Integration
- [x] Set up DeepSeek API credentials
- [x] Create LLM helper function for wish generation
- [x] Implement wish generation with context (occasion, recipient, preferences)
- [x] Handle API errors and rate limiting

## Occasions Management
- [x] Seed predefined occasions (Birthdays, Anniversaries, Holidays, Graduations, Weddings, Congratulations, etc.)
- [x] Create custom occasion functionality
- [x] List all occasions (predefined + user custom)
- [ ] Edit custom occasions
- [x] Delete custom occasions

## Wish Generation
- [x] Backend API for wish generation
- [x] Wish generation interface with occasion selection
- [x] Input fields for recipient details and preferences
- [x] Display generated wish with formatting
- [x] Regenerate wish option
- [x] Copy wish to clipboard functionality

## Wish History
- [x] Save generated wishes to database
- [x] Backend API for wish history
- [x] Display user's wish history
- [x] Delete wishes from history

## Favorites
- [x] Backend API for favorites
- [x] Add wish to favorites
- [x] Remove wish from favorites
- [x] Display favorites list
- [x] Quick access to favorite wishes

## Frontend UI
- [x] Choose design style and color palette
- [x] Responsive layout for desktop and mobile
- [x] Home/Landing page
- [x] Navigation component
- [x] Wish generation page
- [x] Wish history page
- [x] Favorites page
- [x] Occasions management page

## Testing
- [ ] Write vitest tests for authentication
- [ ] Write vitest tests for wish generation
- [ ] Write vitest tests for occasions management
- [ ] Write vitest tests for favorites functionality

## Deployment
- [ ] Final testing of all features
- [ ] Create checkpoint for deployment

## New Features - Production Ready

### Additional Occasions
- [x] Add Eid occasion
- [x] Ensure New Year is in predefined occasions

### Shareable Wish Links
- [x] Database schema for shareable links
- [x] Generate unique shareable URLs
- [x] Public wish view page (no login required)
- [x] Backend API for creating shareable links
- [x] Frontend UI to create and share links

### Admin Panel
- [x] Admin authentication table in database
- [x] Admin login with username/password
- [x] Admin dashboard layout
- [x] User management (view, delete users)
- [x] Wish management (view all wishes)
- [x] System statistics display

### Production Optimizations
- [x] Error handling and validation
- [x] Security with admin authentication


## Branding Cleanup
- [x] Remove "AI" references from all pages
- [x] Remove "Manus" references from all pages
- [x] Update homepage copy
- [x] Update footer text
- [x] Test all functions before delivery


## Bug Fixes
- [x] Fix nested anchor tag error on homepage
- [x] Fix nested anchor in Navigation component
- [x] Fix missing key prop in Navigation component
- [x] Fix remaining nested anchor in Navigation
- [x] Fix nested anchor in Occasions page
- [x] Fix all nested anchors across all pages (Home, Generate, History, Favorites, Occasions)
- [x] Fix nested anchor in Generate page (logged in view)
- [x] Fix logo link nested anchor in Navigation
- [x] Fix Sign In button nested anchor in Navigation


## New Features - Emojis and Templates

### Emoji Support
- [x] Update DeepSeek prompt to include contextual emojis in generated wishes
- [x] Emojis will be automatically added based on occasion context

### Ready-Made Templates
- [x] Create templates database table
- [x] Seed templates for all 21 occasions (64 templates total - 3-4 per occasion)
- [x] Add templates API endpoints (list by occasion)
- [x] Build template browser UI on Generate page
- [x] Allow users to select and use templates directly
- [x] Added tabs to switch between templates and generator
- [x] Templates organized by category (formal, casual, funny, heartfelt)


## New Improvements - User Feedback ✅ ALL COMPLETED

### Social Sharing
- [x] Add share link button after wish generation
- [x] Add social media share buttons (WhatsApp, Facebook, Twitter, Copy Link)
- [x] Integrate with existing shareable links feature

### Occasion Management
- [x] Fix occasion button clicks (Eid, Baby Shower, etc. not working)
- [x] Add "Create Custom Occasion" button on Occasions page (already exists)
- [x] Add custom occasion creation form/dialog (already exists)
- [x] Added click functionality to navigate to Generate page with pre-selected occasion

### Design Improvements
- [x] Add more vibrant colors and dynamic styling
- [x] Fix design issues and improve responsiveness
- [x] Ensure all icons and images display properly
- [x] Add gradient backgrounds and modern UI elements
- [x] Added animated gradient text and backgrounds
- [x] Added glass effect utility class
- [x] Enhanced card hover effects
- [x] Improved occasion cards with better interactions

### SEO Optimization
- [x] Add meta tags (title, description, keywords)
- [x] Add Open Graph tags for social sharing
- [x] Add Twitter Card tags
- [x] Optimize page titles and descriptions
- [x] Added canonical URL and robots meta tag
- [x] Added favicon and apple-touch-icon links

### Portability
- [x] Document deployment instructions for non-Manus environments
- [x] Ensure environment variables are properly configured
- [x] Add README with setup instructions
- [x] Code is fully portable and can run anywhere with Node.js + MySQL


## New Feature - Sender Name Signature

- [x] Add senderName field to wishes table schema
- [x] Update wish generation backend to accept and store sender name
- [x] Add sender name input field to Generate page
- [x] Display sender name at bottom of generated wish card
- [x] Sender name is saved with wishes and displayed in history/favorites
- [x] Sender name appears in shareable wish links


## New Feature - Wish Editing

- [x] Add edit mode toggle button to generated wish display
- [x] Add textarea for editing wish content
- [x] Add live preview panel showing formatted wish
- [x] Allow editing of sender name in edit mode
- [x] Add save/cancel buttons for edit mode
- [x] Preserve formatting and emojis during editing


## New Feature - Download Wish Cards

- [x] Install html2canvas library for generating images from HTML
- [x] Create wish card component with decorative background
- [x] Add gradient backgrounds (purple-pink-orange gradient)
- [x] Include wish text, sender name, and occasion name on card
- [x] Add download button to generated wish display
- [x] Generate image from card HTML using canvas
- [x] Trigger download with proper filename
- [x] Add loading state during image generation


## New Feature - Wish Tone Selector

- [x] Add tone parameter to backend wish generation
- [x] Update DeepSeek prompt to respect tone selection
- [x] Add tone dropdown to Generate page UI
- [x] Implement tone options: Formal, Casual, Funny, Romantic, Religious
- [x] Update wish generation mutation to include tone
- [x] Ready to test each tone option


## New Feature - Anonymous Messaging (NGL-Style)

### Database Schema
- [x] Create anonymous_messages table (receiver_id, message_text, created_at, is_read, is_flagged, optional_hint)
- [x] Create message_reports table for abuse reporting
- [x] Add username field to users table for public links
- [x] Push database schema changes

### Backend API
- [x] POST /api/anonymous/send - Submit anonymous message
- [x] GET /api/anonymous/messages - Get user's received messages
- [x] PATCH /api/anonymous/messages/:id/read - Mark message as read
- [x] DELETE /api/anonymous/messages/:id - Delete message
- [x] POST /api/anonymous/messages/:id/report - Report abusive message
- [x] Add setUsername endpoint for users to claim their anonymous link
- [x] Add unreadCount endpoint
- [ ] Add rate limiting for message submission
- [ ] Add spam/profanity filtering

### Frontend Pages
- [ ] Create /u/:username/anonymous public page for sending messages
- [ ] Add anonymous message input form with emoji/mood selector
- [ ] Create Messages dashboard page for viewing received messages
- [ ] Add inbox-style layout with read/unread states
- [ ] Add delete and report buttons for each message
- [ ] Add "Anonymous Messages" button to homepage
- [ ] Add navigation link to Messages page

### Social Media Sharing
- [ ] Add Instagram Story share button
- [ ] Add Facebook share button
- [ ] Add Messenger share button
- [ ] Generate dynamic OG meta tags for share previews
- [ ] Create share preview image

### Security & Privacy
- [ ] Ensure NO IP address storage
- [ ] Ensure NO user-agent storage
- [ ] Ensure NO device fingerprinting
- [ ] Add CAPTCHA or invisible challenge
- [ ] Implement daily message limits per link
- [ ] Add abuse detection system
- [ ] Admin panel for viewing flagged messages only


### Anonymous Messaging Feature Progress
- [x] Database schema complete
- [x] Backend API endpoints complete
- [x] Public anonymous send page complete
- [x] Messages dashboard complete
- [x] Social media sharing integration complete
- [x] Homepage section added
- [x] Navigation menu updated
- [ ] Rate limiting and spam filtering
- [ ] Final testing

- [x] Create dedicated anonymous messaging landing page
- [x] Replace homepage section with simple button/link
- [x] Update routes and navigation
- [x] Move anonymous messaging button to hero section next to other CTA buttons


## New Feature - Card Design Themes
- [x] Create 6 different gradient background themes (Sunset Glow, Ocean Breeze, Forest Green, Romantic Red, Elegant Dark, Golden Hour)
- [x] Add theme selector UI before download
- [x] Apply selected theme to card generation
- [x] Show theme preview with emoji indicators
- [x] Fix download functionality (resolved by using inline RGB styles instead of Tailwind classes)

## New Improvements - UI Polish & Features

### Card Theme Selector Redesign
- [x] Redesign card theme selector with better visual styling
- [x] Improve layout and spacing of theme options (2-3 column grid with larger cards)
- [x] Add better visual indicators for selected theme (checkmark badge)
- [x] Add gradient overlay with dark background for better text visibility
- [x] Implement hover effects and smooth transitions

### Homepage Button Styling
- [x] Update "Generate Wish" button color to match main theme (purple-pink gradient)
- [x] Update "Browse Occasions" button color to match main theme (purple outline)
- [x] Update "Anonymous Messages 🎭" button color to match main theme (pink outline)

### Anonymous Messages Delete Feature
- [x] Add delete button UI for each anonymous message (red colored with hover effect)
- [x] Implement delete functionality in backend (already exists)
- [x] Add confirmation dialog before deleting message
- [x] Update messages list after deletion with loading state

## New Feature - Batch Operations for Anonymous Messages

### Backend Implementation
- [x] Create batch delete mutation in server/routers.ts
- [x] Add validation for batch delete operation (min 1 message required)
- [x] Handle error cases for batch operations
- [x] Fix createAnonymousMessage to return created message with ID

### Frontend Implementation
- [x] Add checkbox selection for each message
- [x] Implement "Select All" checkbox in header
- [x] Add "Delete Selected" button with count indicator
- [x] Show batch action toolbar when messages are selected
- [x] Add confirmation dialog for batch delete
- [x] Update UI after successful batch deletion (with toast notification)
- [x] Handle edge cases (no selection, all deleted, etc.)
- [x] Add visual indicator for selected messages (ring-2 ring-primary)

### Testing
- [x] Write comprehensive vitest tests for batch delete operations
- [x] Test batch delete with multiple messages
- [x] Test validation (empty array rejection)
- [x] Test ownership verification
- [x] Test select all functionality

## New Improvements - Generate Page Styling & Template Features

### Generate Page Visual Improvements
- [x] Add gradient background to Generate page (purple-to-pink hero section)
- [x] Improve "Create Your Wish" header styling with colors and badge
- [x] Add visual styling throughout the page
- [ ] Fix templates tab switching issue (tabs not showing template content)
- [ ] Enhance ready-made templates section layout

### Ready-Made Template Features
- [x] Add backend saveTemplate mutation to save templates as wishes
- [x] Download and share buttons work for AI-generated wishes
- [x] Card theme selector works for all wish types
- [ ] Fix template tab content display
- [ ] Test download/share functionality with template wishes

## New Feature - Admin Dashboard

### Backend API Endpoints
- [x] Create admin router with role-based access control
- [x] Add getUsersList endpoint (with pagination, search, filters)
- [x] Add updateUserRole endpoint (promote/demote users)
- [x] Add deleteUser endpoint (with cascade delete)
- [x] Add getAnonymousMessagesList endpoint (all messages, not just owner's)
- [x] Add moderateMessage endpoint (delete messages)
- [x] Add getUsageAnalytics endpoint (user count, wish count, message count, growth trends)
- [x] Add adminProcedure middleware for role verification

### Frontend - Admin Dashboard Layout
- [x] Create /admin route and Admin.tsx page
- [x] Design admin dashboard layout with purple gradient header
- [x] Add admin-only navigation item (visible only to admin users)
- [x] Create sections: Overview, Users, Messages, Analytics
- [x] Add tab navigation between sections
- [x] Implement responsive design for admin dashboard

### User Management Interface
- [x] Display users table with search and filters
- [x] Show user details (name, email, role, join date, activity)
- [x] Add role management (promote to admin, demote to user)
- [x] Add user deletion with confirmation
- [x] Add pagination for large user lists

### Anonymous Message Moderation
- [x] Display all anonymous messages (not just owner's)
- [x] Show message details (receiver, content, date, read status)
- [x] Add moderation actions (delete message)
- [x] Add confirmation dialogs for delete actions

### Usage Analytics & Statistics
- [x] Display overview cards (total users, wishes, messages, occasions)
- [x] Show popular occasions (most used)
- [x] Display recent users (last 7 days)
- [x] Show engagement metrics (wishes per user, messages per user)

### Access Control & Security
- [x] Implement adminProcedure middleware on backend
- [x] Add role check on frontend (redirect non-admins)
- [x] Protect all admin routes with role verification
- [x] Test role-based access control

### Testing
- [ ] Write vitest tests for admin endpoints
- [ ] Test user role management
- [ ] Test message moderation
- [ ] Test analytics data accuracy
- [ ] Test access control (non-admin cannot access)
## New Feature - Admin CSV Export

### Backend Implementation
- [x] Create exportUsers endpoint to generate CSV of user data
- [x] Create exportMessages endpoint to generate CSV of anonymous messages
- [x] Add date range filtering for exports
- [x] Include all relevant fields (users: id, name, email, role, created_at, etc.)
- [x] Include message fields (id, receiver, content, created_at, is_read, etc.)
- [x] Add proper CSV formatting and escaping

### Frontend Implementation
- [x] Add "Export CSV" button in Users management tab
- [x] Add "Export CSV" button in Messages moderation tab
- [x] Implement CSV download trigger from frontend
- [x] Add loading states during export generation
- [x] Show success/error notifications

### Testing
- [x] Write vitest tests for CSV export endpoints (8/8 passing)
- [x] Test user data export with various filters
- [x] Test message data export with date ranges
- [x] Test CSV file format and data integrity
- [x] Test access control (admin only)
- [x] Test empty results handling

## New Feature - Admin Broadcast Messaging

### Database Schema
- [x] Create broadcast_messages table (admin_id, subject, content, recipient_filter, created_at, sent_at)
- [x] Create broadcast_recipients table (broadcast_id, user_id, delivered_at, read_at)
- [x] Create user_notifications table for user inbox
- [x] Add indexes for efficient querying
- [x] Push database schema changes

### Backend API
- [x] Create sendBroadcast endpoint (admin only)
- [x] Add getBroadcastHistory endpoint (pagination, filters)
- [x] Add getRecipientCount endpoint (with filtering)
- [x] Add recipient filtering logic (all users, admins only, regular users only)
- [x] Implement message delivery tracking
- [x] Add validation for message content and subject
- [x] Fix insertId handling for MySQL bigint compatibility

### Frontend - Broadcast Composer
- [x] Create Broadcast tab in admin dashboard
- [x] Build message composer with subject and content fields
- [x] Add recipient selector (All Users, Admins Only, Regular Users Only)
- [x] Add message preview panel
- [x] Add send button with confirmation dialog
- [x] Show estimated recipient count before sending
- [x] Add loading state during message sending

### Broadcast History & Analytics
- [x] Display list of sent broadcasts with stats
- [x] Show delivery metrics (sent, delivered, read counts)
- [x] Add date/time sent information
- [x] Show recipient filter information

### User Notification System
- [x] Create notifications table for user inbox
- [x] Add notifications link to navigation (with Bell icon)
- [x] Create notifications page for users to view broadcasts
- [x] Mark notifications as read functionality
- [x] Add notification count API endpoint
- [x] Add unread/all filter for notifications

### Testing
- [x] Write vitest tests for broadcast endpoints (14/14 passing)
- [x] Test recipient filtering logic
- [x] Test delivery tracking
- [x] Test access control (admin only)
- [x] Test message validation
- [x] Test notification creation and retrieval
- [x] Test mark as read functionality


## Major System Overhaul - Custom Authentication & Support System

### Custom Authentication System (Replace Manus OAuth) - Phase 2 In Progress 🔄
- [x] Update database schema: add username, passwordHash fields to users table
- [x] Install bcryptjs for password hashing
- [x] Install jsonwebtoken for JWT tokens
- [x] Update existing OAuth users with auto-generated usernames
- [x] Create dual authentication system foundation (OAuth + local)
- [x] Fix all TypeScript errors and database conflicts
- [x] Resolve migration issues
- [x] Create registration endpoint (POST /api/auth/register)
- [x] Create login endpoint (POST /api/auth/login)
- [x] Implement JWT token generation and verification
- [x] Create registration page UI with validation
- [x] Create login page UI (username/password fields)
- [x] Add "Create Account" and "Forgot Password" links
- [x] Add routes for /login and /signup
- [ ] Implement JWT session management in frontend
- [ ] Update authentication middleware to support JWT
- [ ] Test registration and login flow end-to-end
- [ ] Add logout functionality for JWT sessions

### User Profile Management
- [ ] Add profile fields to database (avatar_url, bio, display_name)
- [ ] Create profile update endpoint
- [ ] Create avatar upload endpoint (S3 storage)
- [ ] Build user profile page UI
- [ ] Add profile picture upload with preview
- [ ] Add username change functionality
- [ ] Add display name and bio fields
- [ ] Add profile settings (email, password change)
- [ ] Add "Profile" link to navigation
- [ ] Test profile updates and avatar upload

### Live Chat Support System
- [ ] Create chat_conversations table (user_id, status, created_at, updated_at)
- [ ] Create chat_messages table (conversation_id, sender_type, sender_id, message, created_at)
- [ ] Create support_requests table (user_id, email, status, created_at)
- [ ] Add chat widget component (bottom-right corner)
- [ ] Implement email submission before chat
- [ ] Create chat UI with message history
- [ ] Add real-time message updates (polling or websockets)
- [ ] Create admin chat management in admin panel
- [ ] Add "Support Chats" tab to admin dashboard
- [ ] Show active conversations with user info
- [ ] Admin can view and reply to chats
- [ ] Add notification for new chat messages
- [ ] Test end-to-end chat functionality

### Footer Links & Help Pages
- [ ] Create Contact page
- [ ] Create Report Problem page
- [ ] Create Help/FAQ page
- [ ] Add footer component with links
- [ ] Add contact form submission
- [ ] Connect contact form to admin panel
- [ ] Style footer consistently

### Admin-Managed Password Recovery
- [ ] Create password_reset_requests table (user_id, status, created_at)
- [ ] Add "Forgot Password" link on login page
- [ ] Create forgot password request page
- [ ] Submit request to admin (no email sending)
- [ ] Add "Password Requests" tab in admin panel
- [ ] Admin can view pending requests
- [ ] Admin can set new password for user
- [ ] Send notification to user with new password
- [ ] User can login with admin-provided password
- [ ] Test password recovery flow

### Admin API Key Management
- [ ] Create api_settings table (key_name, key_value, updated_at, updated_by)
- [ ] Add "API Settings" tab in admin dashboard
- [ ] Create DeepSeek API key update form
- [ ] Save API key to database (encrypted)
- [ ] Update LLM helper to read API key from database
- [ ] Add validation for API key format
- [ ] Test API key update and wish generation
- [ ] Add other configurable settings (rate limits, etc.)

### Testing & Validation
- [ ] Write vitest tests for custom authentication
- [ ] Test registration with validation
- [ ] Test login with correct/incorrect credentials
- [ ] Test JWT token generation and verification
- [ ] Test profile updates and avatar upload
- [ ] Test chat message sending and receiving
- [ ] Test admin chat management
- [ ] Test password recovery flow
- [ ] Test API key management
- [ ] End-to-end testing of all features


### Live Chat Support Widget - Complete ✅
- [x] Create chat database schema (support_conversations, support_messages tables)
- [x] Push database migrations for chat tables
- [x] Create chat backend API endpoints
  - [x] Create conversation endpoint
  - [x] Send message endpoint
  - [x] Get conversation messages endpoint
  - [x] Get all conversations (admin) endpoint
  - [x] Admin reply endpoint
  - [x] Close conversation endpoint
  - [x] Get unread count endpoint
- [x] Build chat widget component (bottom-right corner popup)
  - [x] Email submission form
  - [x] Chat interface with message list
  - [x] Message input and send
  - [x] Minimize/maximize functionality
  - [x] Real-time message polling (3 second interval)
- [x] Create admin chat management panel
  - [x] List all conversations (active and closed)
  - [x] View conversation details
  - [x] Reply to user messages
  - [x] Mark conversations as closed
  - [x] Real-time updates (5 second interval)
- [x] Write vitest tests for chat functionality (17/17 passing)
- [x] Test end-to-end chat flow

### JWT Session Management - Complete ✅
- [x] Create JWT token storage utilities (localStorage)
- [x] Create token validation and refresh logic
- [x] Update authentication context to handle JWT tokens
- [x] Update tRPC client to include JWT tokens in Authorization header
- [x] Update backend middleware to validate JWT tokens
- [x] Implement JWT logout functionality (clear token)
- [x] Update protected routes to support JWT authentication
- [x] Test login flow with JWT tokens
- [x] Test registration flow with JWT tokens
- [x] Test logout flow for JWT users
- [x] Write vitest tests for JWT authentication (15/15 passing)


### Chat Notification Badges - Complete ✅
- [x] Add backend endpoint for user unread message count
- [x] Update ChatWidget with notification badge
  - [x] Show badge when admin has replied
  - [x] Real-time polling for unread count (5 second interval)
  - [x] Clear badge when user opens chat
  - [x] Animated pulse effect on badge
  - [x] Show "9+" for counts over 9
- [x] Update admin dashboard Support tab with badge
  - [x] Show count of conversations awaiting admin response
  - [x] Real-time updates (10 second interval)
  - [x] Show "99+" for counts over 99
- [x] Write vitest tests for notification functionality (12/12 passing)
- [x] Test end-to-end notification flow


### NGL-Style Shareable Link System - Complete ✅
- [x] Add Open Graph meta tags for rich social previews
  - [x] Dynamic meta tags based on username
  - [x] App logo, username, CTA text in preview
  - [x] Twitter Card support
- [x] Create platform-specific share link generators
  - [x] Instagram Story share (link sticker + fallback copy)
  - [x] WhatsApp share with prefilled message
  - [x] Messenger share with prefilled message
  - [x] Facebook share
  - [x] Twitter/X share
  - [x] Generic copy link functionality
  - [x] Native share API support
- [x] Enhance AnonymousSend page UI
  - [x] Dark mode gradient design (purple/pink)
  - [x] Centered avatar display with trust badge
  - [x] Trust-focused layout
  - [x] Anonymity reassurance text
  - [x] Responsive design
  - [x] Rotating placeholder examples
  - [x] Keyboard shortcut (Cmd/Ctrl + Enter)
- [x] Add ShareButtons component
  - [x] Platform-specific share buttons (Instagram, WhatsApp, Messenger, Facebook, Twitter)
  - [x] Copy link button with visual feedback
  - [x] Compact and full variants
  - [x] Integrated into Messages page
- [x] Write tests for share link generation (20/22 passing, 2 skipped browser-only tests)
- [x] Test end-to-end sharing flow


### Instagram Story Template Generator - Complete ✅
- [x] Create StoryTemplateGenerator component
  - [x] Canvas-based rendering (1080x1920px)
  - [x] Dynamic username and link embedding
  - [x] Live preview functionality (270x480px scaled preview)
- [x] Design pre-built story templates
  - [x] Gradient Glow theme (purple/pink/orange gradient with glow effects)
  - [x] Clean Minimal theme (black and white minimalist design)
  - [x] Bold Impact theme (high contrast pink/yellow/black)
  - [x] Neon Nights theme (dark background with neon cyan/magenta/yellow)
  - [x] Soft Elegant theme (pastel pink/purple/indigo gradients)
- [x] Add customization controls
  - [x] Template selection via radio buttons
  - [x] Real-time preview updates
  - [x] Template descriptions and themes
- [x] Implement export functionality
  - [x] Download as PNG (1080x1920px)
  - [x] Native Web Share API for mobile
  - [x] Fallback to download if share unavailable
- [x] Integrate into Messages page
  - [x] "Create Instagram Story Template" button
  - [x] Modal dialog with two-column layout
  - [x] Template selection on left, preview on right
- [x] Test template generation
  - [x] All 5 templates render correctly
  - [x] Download functionality working
  - [x] Share functionality with mobile fallback


### QR Code Integration for Story Templates - Complete ✅
- [x] Install QR code generation library (qrcode + @types/qrcode)
- [x] Create QR code generation utility function (QRCode.toDataURL)
- [x] Update Gradient Glow template with QR code (white background, bottom center)
- [x] Update Clean Minimal template with QR code (black border, minimalist style)
- [x] Update Bold Impact template with QR code (yellow background, bold style)
- [x] Update Neon Nights template with QR code (neon cyan border with glow effect)
- [x] Update Soft Elegant template with QR code (white card with shadow)
- [x] Add QR code toggle control (Switch component)
- [x] Style QR codes to match each template theme
- [x] Add "Scan to send" instructions to all templates
- [x] QR codes positioned at bottom of stories (300x300px)
- [x] Automatic QR code generation on URL/toggle change
- [x] Test QR code generation and rendering


### Native Social Media Story Sharing - Complete ✅
- [x] Research Instagram story sharing URL schemes and APIs
- [x] Research Facebook story sharing APIs
- [x] Research WhatsApp status sharing methods
- [x] Research Messenger story sharing APIs
- [x] Implement Web Share API Level 2 for image sharing
- [x] Create share utility functions for each platform (storyShare.ts)
- [x] Update StoryTemplateGenerator with platform-specific share buttons
- [x] Add Instagram story share button with icon
- [x] Add Facebook story share button with icon
- [x] Add WhatsApp status share button with icon
- [x] Add Messenger story share button with icon
- [x] Implement platform detection (isMobile function)
- [x] Add fallback to download if native sharing unavailable
- [x] Web Share API Level 2 support with file sharing
- [x] URL scheme fallbacks for native apps
- [x] User guidance alerts for manual sharing
- [x] 2x2 grid layout for share buttons
- [x] Separate download section


### Dual Authentication System (OAuth + Custom) - Complete ✅
- [x] Update Login page to show both auth options
  - [x] "Sign in with Google" (Manus OAuth) button at top
  - [x] Username/password input fields below
  - [x] "Sign In" button for custom auth
  - [x] "Create Account" link to registration page
  - [x] "Or continue with" divider between auth methods
- [x] Verify backend endpoints are working
  - [x] auth.register endpoint (authEndpoints.ts)
  - [x] auth.login endpoint (authEndpoints.ts)
  - [x] JWT token generation with 7-day expiry
  - [x] Password hashing with bcrypt (10 rounds)
  - [x] Username uniqueness validation
  - [x] Password strength validation (min 6 chars)
- [x] Update Signup page to match Login page style
  - [x] "Sign up with Google" OAuth button at top
  - [x] Username/password registration form below
  - [x] "Sign In" link back to Login page
  - [x] "Or continue with" divider
- [x] Both auth methods fully functional
  - [x] OAuth login redirects to Manus portal
  - [x] Custom login stores JWT token
  - [x] Registration creates user and logs in
  - [x] Both methods create proper sessions
  - [x] JWT tests already passing (15/15)


### User Profile Management Page - Complete ✅
- [x] Create Profile page UI
  - [x] Profile header with avatar (24x24) and basic info
  - [x] Account Information section (name, username, email, bio)
  - [x] Profile Picture upload section with file input
  - [x] Password Change section (only for custom auth users)
  - [x] Account Details section (login method, creation date, role)
  - [x] Responsive design with max-w-4xl container
  - [x] Edit/Cancel toggle for profile editing
  - [x] Upload button overlay on avatar
- [x] Backend profile endpoints
  - [x] user.updateProfile endpoint (name, email, bio)
  - [x] user.uploadAvatar endpoint (base64 image upload)
  - [x] user.changePassword endpoint (with current password verification)
  - [x] Uses existing auth.me endpoint for profile data
- [x] Profile picture upload with S3
  - [x] File upload handling (FileReader API)
  - [x] Image validation (max 5MB, image/* only)
  - [x] S3 storage integration via storagePut
  - [x] Update user avatarUrl in database
  - [x] Random filename with nanoid
- [x] Password change functionality
  - [x] Verify current password with bcrypt
  - [x] Validate new password (min 6 chars)
  - [x] Password confirmation matching
  - [x] Update password hash with bcrypt
  - [x] Only shown for loginMethod="local" users
- [x] Account details display
  - [x] Display login method (Google OAuth vs Username & Password)
  - [x] Show account creation date
  - [x] Show account role (Admin/User badge)
  - [x] OAuth/Custom account badge
- [x] Add /profile route to App.tsx
- [x] Add Profile link to Navigation (User icon + name)
- [x] Create useAuth hook for auth state


### Email Notifications System - Complete ✅
- [x] Research and configure email service (Resend API)
- [x] Create email notification helper functions (emailService.ts)
- [x] Implement anonymous message notifications
  - [x] Email user when they receive new anonymous message
  - [x] Include message preview in email (100 char limit)
  - [x] Add "View Messages" link in email
- [x] Implement support chat notifications
  - [x] Email user when admin replies to their chat
  - [x] Include reply preview in email (150 char limit)
  - [x] Add "Continue Chat" link in email
- [x] Implement admin notifications
  - [x] Email all admins when new support chat is created
  - [x] Include user email and initial message
  - [x] Add "Reply Now" link to admin panel
- [x] Create HTML email templates
  - [x] Anonymous message notification template (purple gradient)
  - [x] Support chat reply template (pink gradient)
  - [x] Admin notification template (orange gradient)
- [x] Async email sending (non-blocking)
- [x] Write tests for email notifications (12/12 passing)


### Footer Credit - Complete ✅
- [x] Add "Created by Milton" footer to Home page
