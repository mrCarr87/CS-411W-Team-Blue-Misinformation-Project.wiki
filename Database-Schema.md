**Authors:** Ricardo Neri

# Database Schema

## Overview
The database stores users, submitted articles, extracted content, and credibility analysis results. It is designed to track relationships between users, articles, and sources while supporting scalable analysis.

<img width="1125" height="371" alt="6112ffd3-eaea-4463-a2d7-a72d54d6e34e" src="https://github.com/user-attachments/assets/16a68762-819e-489d-b969-4dd3ceb9d7dc" />

## Database Overview
The database consists of interconnected tables that manage users, article submissions, extracted article data, credibility scores, and supporting evidence.

## Core Tables
- **Users** – Stores account and authentication data  
- **Submissions** – Tracks user-submitted URLs  
- **Articles** – Stores extracted article content and metadata  
- **Sources** – Stores domain-level credibility information  

## Analysis Tables
- **Credibility Scores** – Stores AI-generated scores and verdicts  
- **Claims** – Extracted claims from articles  
- **Evidence Links** – External sources used to verify claims  

## Additional Tables
- **Saved Articles** – Allows users to save articles  
- **Logs** – Tracks user activity  

## Relationships
- One **user → many submissions**  
- One **submission → one article**  
- One **article → one source**  
- One **article → many claims**  
- One **claim → many evidence links**  
- One **article → one credibility score**  

## Key Design Choices
- **Sources stored separately**  
  Enables domain-level credibility tracking and avoids repeated analysis  

- **Submissions linked to users**  
  Allows history tracking and user-specific features  

- **Separate analysis tables**  
  Keeps AI results modular and scalable  
