# Medium Project: Photo-sharing community

Build a small photo-sharing app inspired by common social feeds. Use your own name and visual design; the goal is to practice the product patterns, not reproduce another service's branding or interface.

**Suggested time:** 2–3 weeks  
**Suggested roles:** Visitor, signed-in member, moderator

## Core user flows

- A member creates a profile and publishes a post with an image, caption, and optional alt text.
- A member follows or unfollows another member and sees posts from followed accounts in a feed.
- Members can like a post once, remove their like, and add or delete their own comments.
- A visitor can view public profiles and posts; member-only actions require sign-in.
- A moderator can hide a reported post and record why it was hidden.

## Minimum requirements

- Define data for users, profiles, posts, follows, likes, comments, and reports.
- Validate caption length and image type/size. Use local sample files or an approved test image service.
- Support pagination or a clear bounded feed; do not load an unlimited history at once.
- Prevent duplicate follows and likes; enforce ownership and moderator permissions on the server.
- Show loading, empty, success, and failure states. Give images useful alt text or mark them decorative.
- Add tests for permission checks, duplicate likes, and comment validation.
- Document setup, sample accounts or seed data, and the image storage approach.

## Suggested milestones

1. Profile and post CRUD with sample users.
2. Follow graph and paginated feed.
3. Likes, comments, and server-side permission checks.
4. Reporting and moderation, tests, and UI polish.

## Stretch ideas

Bookmarks, hashtag search, notifications using a local mock, image processing, or an activity view. Discuss privacy, content visibility, and deletion behavior before adding real accounts.
