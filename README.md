# Netflix-Product-Disection-of-Relational-Database


## Overview
This project presents a detailed product dissection of Netflix, one of the world’s leading online streaming platforms. The project explains Netflix’s business model, core features, real-world problems solved, and database schema design using an Entity Relationship (ER) model.

---

# Company Overview

Netflix was founded in 1997 by Reed Hastings and Marc Randolph. Initially launched as a DVD rental service, Netflix later transformed into a subscription-based online streaming platform.

- **Headquarters:** Los Gatos, California, USA
- **Industry:** Entertainment & Streaming
- **Available In:** 190+ countries
- **Business Model:** Subscription-based streaming service

Netflix became popular because of:
- Affordable subscription plans
- High-quality streaming
- Personalized recommendations
- Global and regional content
- Ad-free entertainment experience

---

# Product Dissection

Netflix is an online streaming platform that allows users to watch:
- Movies,TV-Shows,Anime etc.

Users can stream content anytime and anywhere using:
- Smartphones, Tablets,Laptops,Smart TVs

Key highlights of Netflix include:
- On-demand streaming,Offline downloads,Multiple user profiles,AI-based recommendations,Netflix Originals,Multi-device support

---

# Real-World Problems Solved by Netflix

## 1. Limited Access to Entertainmet
## 2. Dependency on Physical Media
## 3. Lack of Global Content Access
## 4. Interrupted Viewing Experience
## 5. Difficulty Finding Good Content
## 6. Entertainment During Travel

### Solution
1.Netflix introduced on-demand streaming, allowing users to watch content anytime according to their convenience.
2.Netflix provides digital streaming, eliminating the need for physical media.
3.Netflix offers multilingual subtitles and content from different countries.
4.Netflix provides mostly ad-free streaming plans for uninterrupted entertainment.
ETC.
---


# Top Features of Netflix

- On-Demand Streaming
- Personalized Recommendations
- Multi-Device Access
- Offline Downloads
- Multiple User Profiles
- Continue Watching
- Ad-Free Experience
- Netflix Originals
- Global & Regional Content
- User-Friendly Interface

---

# Database Schema Design

The Netflix database schema includes multiple entities representing different components of the platform.

## Main Entities:
### 1. Show
Stores information about movies and TV shows.

**Attributes:**
- show_id (Primary Key)
- title
- release_date
- content_type
- country

---

### 2. Actor
Stores actor information.

**Attributes:**
- actor_id (Primary Key)
- actor_name
- actor_age
- actor_awards

---

### 3. Director
Stores director information.

**Attributes:**
- director_id (Primary Key)
- director_name
- director_awards

---

### 4. Genre
Stores genre details.

**Attributes:**
- genre_id (Primary Key)
- genre_name
- genre_rating
- watch_hours

---

### 5. User
Stores user information.

**Attributes:**
- user_id (Primary Key)
- user_name
- user_age
- user_country

---

### 6. Subscription
Stores subscription details.

**Attributes:**
- subscription_id (Primary Key)
- user_id (Foreign Key)
- subscription_price
- subscription_date
- subscription_members

---

### 7. Award
Stores award information.

**Attributes:**
- award_id (Primary Key)
- show_id (Foreign Key)
- award_date
- award_nominee
- award_category

---

### 8. Show_Actor
Represents many-to-many relationship between shows and actors.

**Attributes:**
- show_id (Foreign Key)
- actor_id (Foreign Key)

---

### 9. Show_Genre
Represents many-to-many relationship between shows and genres.

**Attributes:**
- show_id (Foreign Key)
- genre_id (Foreign Key)

---

### 10. Show_Director
Represents many-to-many relationship between shows and directors.

**Attributes:**
- show_id (Foreign Key)
- director_id (Foreign Key)

---

### 11. Watch_History
Tracks user viewing activity.

**Attributes:**
- watch_id (Primary Key)
- user_id (Foreign Key)
- show_id (Foreign Key)
- watch_time
- progress

---

# Relationships

- A show can have multiple actors.
- A show can belong to multiple genres.
- A show can have one or more directors.
- Users can watch multiple shows.
- Users can have subscriptions.
- Shows can receive multiple awards.

---

# ER Diagram

The ER Diagram visually represents the relationship between:
- Users
- Subscriptions
- Shows
- Actors
- Directors
- Genres
- Awards
- Watch History

It helps in understanding the database structure and data flow within Netflix.

---

# Conclusion

This project demonstrates how Netflix revolutionized digital entertainment through innovative streaming solutions and personalized user experiences. The ER diagram and schema design provide a structured representation of how large-scale streaming platforms manage users, content, subscriptions, and recommendations efficiently.

The project also highlights how proper database design improves scalability, reduces redundancy, and supports efficient data management.

---

# Technologies & Concepts Used

- DBMS Concepts
- ER Diagram Design
- Relational Schema Design
- Product Dissection
- Case Study Analysis

---

# Author

Created as part of a DBMS/Product Dissection project on Netflix.
