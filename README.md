# 🔍 Lost and Found Portal

The **Lost and Found Portal** is a web-based application designed to help users report lost belongings and find items reported by others. It provides a centralized platform where users can submit lost-item reports, browse found items, and claim belongings through an organized process.

The portal also includes an administrative interface to manage reported items and claims.

## 🚀 Features

- **User Registration:** Allows users to create an account.
- **User Login:** Separate login interfaces for different user roles.
- **Report Lost Items:** Users can submit reports about their lost belongings.
- **Report Found Items:** Users can report items they have found.
- **Browse Found Items:** Fetch and view available found-item records.
- **Claim Items:** Users can submit claims for items they believe belong to them.
- **Claim Management:** Supports updating claim information.
- **Admin Panel:** Provides an administrative interface for managing portal activities.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Webpage structure |
| CSS | Styling and layout |
| PHP | Backend functionality and server-side processing |
| MySQL | Database management |
| JavaScript | Client-side interactivity |

*Note: MySQL, CSS, and JavaScript are listed as likely supporting technologies; verify their actual usage in the source code.*

## 📁 Project Structure

```text
Lost-and-Found-Portal/
│
├── README.md
│
├── admin.htm               # Admin interface
├── admin.php               # Admin backend functionality
│
├── ai.htm                  # Additional application interface
│
├── claim.htm               # Item claim interface
├── submit_claim.php        # Handles claim submissions
├── update_claim.php        # Updates claim information
│
├── fetch_found_items.php   # Fetches found-item records
│
├── login_c.htm             # Login interface
├── login_r.htm             # Login interface
├── register.htm            # User registration interface
│
├── report.htm              # Item reporting interface
└── report.php              # Handles item reports
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Move the Project into the Server Directory

If you are using XAMPP, place the project folder inside:

```text
C:\xampp\htdocs\
```

### 3. Start XAMPP

- Open XAMPP Control Panel.
- Start Apache.
- Start MySQL.

### 4. Configure the Database

- Open phpMyAdmin.
- Create a new database for the project.
- Import the database SQL file if available.
- Update the database connection settings in the PHP files according to your local configuration.

### 5. Run the Application

Open your browser and navigate to:

```text
http://localhost/Lost-and-Found-Portal/
```

## 🔄 Application Workflow

1. **User Registration:** Users register through the registration interface.
2. **User Authentication:** Registered users log in to access the portal.
3. **Item Reporting:** Users submit information about lost or found belongings.
4. **Item Discovery:** Found-item information is retrieved and displayed.
5. **Claim Submission:** Users submit a claim for a matching item.
6. **Claim Updates:** Claim information can be updated through the corresponding functionality.
7. **Administration:** Administrators access the admin interface to manage portal activities.

## 📌 Main Modules

| Module | Files |
|---|---|
| Authentication | `register.htm`, `login_c.htm`, `login_r.htm` |
| Administration | `admin.htm`, `admin.php` |
| Item Reporting | `report.htm`, `report.php` |
| Found Items | `fetch_found_items.php` |
| Item Claims | `claim.htm`, `submit_claim.php`, `update_claim.php` |
| Additional Interface | `ai.htm` |

## 🔮 Future Enhancements

- Add image uploads for lost and found items.
- Implement advanced search and filtering.
- Add email notifications for matching items.
- Introduce location-based item discovery.
- Improve claim verification and tracking.
- Enhance the user interface for mobile devices.
- Implement stronger authentication and access controls.

## 🤝 Contributing

Contributions and suggestions are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch to GitHub.
5. Submit a Pull Request.

## 📄 License

This project is developed for educational purposes.

---

**Developed by [Anshuman Chakravorty](https://github.com/Anshuman101010)**

⭐ If you find this project useful, consider giving the repository a star!
