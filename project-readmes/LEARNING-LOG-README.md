# Learning Log

A Django web application for self-directed learners who want to organise study notes by topic and keep a dated record of their progress.

## Business Case

### Problem
Learners studying multiple subjects can struggle to keep structured, chronological notes tied to specific topics. Notes scattered across files and notebooks make it harder to track progress.

### Users
Students, bootcamp participants and self-taught developers who track progress across technical subjects.

### Value
Learning Log provides one authenticated place to organise topics and record study entries. A learner can register, create a topic and add a dated entry in a short workflow.

### Core user stories
- As a learner, I can register and log in so my learning records remain private.
- I can create named topics to organise notes by subject.
- I can add timestamped entries to a topic.
- I can view a topic's entries with the most recent progress first.
- I can edit an entry to correct or expand my notes.

## Tech Spec

### Stack
- Python 3.13 and Django
- HTML5, Django Templates and django-bootstrap5
- SQLite
- GitHub for source control
- PythonAnywhere for hosting

### Data model
- **User:** Django's built-in authentication user.
- **Topic:** text (maximum 200 characters), creation timestamp and owner foreign key.
- **Entry:** topic foreign key, text and creation timestamp.

### Main routes
| Route | Purpose |
|---|---|
| `/` | Public landing page |
| `/topics/` | List the signed-in user's topics |
| `/topics/<topic_id>/` | Topic detail and entries |
| `/new_topic/` | Create a topic |
| `/new_entry/<topic_id>/` | Add an entry |
| `/edit_entry/<entry_id>/` | Edit an entry |
| `/accounts/login/` | Log in |
| `/accounts/logout/` | Log out |
| `/accounts/register/` | Register |

### Security
Topic and entry views require authentication and verify ownership before displaying or changing records. Production configuration disables DEBUG, injects SECRET_KEY through the WSGI environment, and configures trusted HTTPS origins.

## User Guide

1. Open the [Learning Log application](https://nsika.pythonanywhere.com/).
2. Register a new account or log in.
3. Open **Topics** and choose **Add a new topic**.
4. Enter a subject name, such as Django Deployment, and save it.
5. Open the topic and select **Add new entry**.
6. Write your learning notes and save. The entry receives an automatic date and time.
7. To update a note, open the topic, select **Edit entry**, make changes and save.

## Links
- [Live application](https://nsika.pythonanywhere.com/)
- [GitHub repository](https://github.com/nxumalonsika83-svg/django_project_two)
- [PythonAnywhere account](https://www.pythonanywhere.com/user/nsika/)

## Scope notes
The documented first version does not include public sharing of logs, rich-text/file attachments, cross-topic tagging or email password resets.
