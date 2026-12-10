# ToolShare

A neighbourhood tool-sharing web application. Users can list tools, browse available equipment and manage borrowing requests.

## Business Case

### Problem
Residents often own tools that are used only occasionally, while neighbours may buy duplicate equipment for one-off tasks.

### Users
People in a residential community who need tools for occasional projects and prefer borrowing over purchasing.

### Value
ToolShare keeps tool listings, availability and borrow requests organised in one place. A neighbour can list a tool and another neighbour can find and request it through a focused workflow.

### User roles and stories
- **Tool owner:** lists tools, reviews incoming requests, approves or declines requests, and marks tools as returned.
- **Tool borrower:** browses and searches by name or category, requests available tools and tracks request status.
- Users can register, log in and log out securely.

## Tech Spec

### Stack
- Python (3.12+; PythonAnywhere deployment documented with Python 3.13) and Django
- Pillow for optional tool-photo uploads
- HTML templates and Django forms
- SQLite
- GitHub and PythonAnywhere

### Data model
- **User:** Django's configured authentication user model.
- **Tool:** owner, name (maximum 100 characters), category, description, optional photo and availability status (`available` or `borrowed`).
- **BorrowRequest:** tool, borrower, status (`pending`, `approved` or `declined`) and request timestamp.

### Main routes
| Route | Purpose |
|---|---|
| `/` | Browse/search/filter tools |
| `/tools/<pk>/` | Tool detail |
| `/tools/add/` | List a tool |
| `/tools/<pk>/request/` | Submit a borrow request (POST) |
| `/requests/mine/` | View own requests |
| `/tools/mine/` | Owner dashboard |
| `/requests/<pk>/approve/` | Approve a request (POST) |
| `/requests/<pk>/decline/` | Decline a request (POST) |
| `/tools/<pk>/returned/` | Mark a tool returned (POST) |
| `/register/` | Register |
| `/accounts/login/` | Log in |
| `/accounts/logout/` | Log out (POST) |

### Business rules and security
- A tool's owner is assigned from the authenticated request user, not from user-submitted owner data.
- Users cannot request their own tools, unavailable tools, or submit duplicate pending requests for the same tool.
- Only the tool owner can approve or decline requests.
- Approval updates the request and tool status together in an atomic transaction.
- State-changing actions use POST requests with CSRF protection.

## User Guide

1. Open the [ToolShare application](https://nsika05.pythonanywhere.com/).
2. Register with a username, email address and password, or log in.
3. Browse the catalogue. Search by tool name and/or filter by category.
4. Open a tool's detail page to read its description and check availability.
5. To borrow another user's available tool, select **Request this tool**.
6. Open **My requests** to track Pending, Approved or Declined requests.
7. To list equipment, select **Add a tool**, enter its name and category, and optionally add a description and photo.
8. Open **My tools** to review incoming requests. Approve or decline pending requests.
9. After an approved tool is returned, select **Mark as returned** to make it available again.

## Links
- [Live application](https://nsika05.pythonanywhere.com/)
- [GitHub repository](https://github.com/nxumalonsika83-svg/tool-share-app)
- [PythonAnywhere account](https://www.pythonanywhere.com/user/nsika05/)

## Scope notes
The documented first version excludes in-app messaging, payments/deposits, ratings/reviews and native mobile applications. Email notification on approval is documented as a stretch goal.
