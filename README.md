# MiChat — Real-Time Chat App 💬⚡

MiChat is a fully responsive real-time chat application built with **Next.js**, **ConvexDB**, **Clerk**, and **shadcn/ui**. It supports user authentication, friend requests, group messaging, and full read receipt functionality — all with seamless live updates.

## 🚀 Features

- 🔐 **Authentication**: Sign up / log in with **Clerk**, complete session handling and user management.
- 🌐 **Real-Time Messaging**: Leveraging **ConvexDB’s** reactive data model for instant sync across users.
- 👫 **Friend Requests**: Complete CRUD operations — send, accept, reject, and cancel.
- 👥 **Group Chats**: Create and manage dynamic group conversations.
- ✅ **Read Receipts**: Accurate message read tracking in both private and group chats.
- 📱 **Responsive UI**: Mobile-first design using **shadcn/ui** and Tailwind CSS for clean, modern UX.

## 🛠️ Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Backend**: [ConvexDB](https://www.convex.dev/)
- **Authentication**: [Clerk](https://clerk.dev/)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/)
- **Styling**: Tailwind CSS

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/stack-dark.png">
  <img alt="Architecture of MiChat: the Next.js app runs on Cloudflare Workers and syncs chats with Convex over a websocket. Clerk handles sign-in, issues the JWT that Convex checks, and sends user webhooks to Convex. LiveKit carries calls with room tokens from the app, and UploadThing stores files." src="docs/stack.png">
</picture>
