# Project Blueprint

## Overview

This project is a Flutter application that provides a Reddit-like experience. Users can create posts with a title and content, and vote on them. The application is designed to be simple and intuitive, with a focus on usability and a clean user interface.

## Features

- **Create Posts**: Users can create new posts by providing a title and content.
- **View Posts**: Posts are displayed in a list, with the title, content, and vote count.
- **Vote on Posts**: Users can upvote or downvote posts.
- **Modern UI**: The application uses the `google_fonts` package for a clean and modern text style.

## Structure

- **main.dart**: The main entry point of the application. It contains the `RedditApp`, `PostListScreen`, and `Post` classes.
- **Post**: A data class that represents a post, with a title, content, and vote count.
- **PostListScreen**: A stateful widget that displays the list of posts and allows users to create new posts.
- **RedditApp**: The root widget of the application, which sets up the theme and initial screen.
