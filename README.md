# 🎯 Conditional Form Automation using n8n (IF Node)
A smart workflow automation built with n8n that automatically captures, evaluates, and routes form submissions based on user input using conditional logic.

## 📌 Project Overview
This project automates a simple form handling system using conditional logic.
When a user submits a form, the system:


Evaluates the input using an IF node


Categorizes the request (Support / Others)


Routes it to the correct Google Sheet


Stores the data automatically for further processing



## 🚀 Features


✅ Form submission using n8n Form Trigger


✅ Conditional routing using IF node


✅ Separate Google Sheets storage


✅ Automatic data handling


✅ Real-time workflow execution


✅ No-code / low-code implementation



## 🧩 Tech Stack
ToolPurposen8nWorkflow automation platformGoogle SheetsData storagen8n Form TriggerForm creation

## 🔁 Workflow Architecture
[Form Trigger]
↓
[IF Node - Check Category]
↙               ↘
Support          Others
↓                 ↓
[Google Sheet]   [Google Sheet]

## 📋 Form Fields
The form collects the following details:


Name — User's name


Email — User's email address


Category — Support / Sales / General


Message — User query



## 📁 Google Sheets Structure

Two separate spreadsheets are used:
Support Requests
| Name | Email | Category | Message |
General Requests
| Name | Email | Category | Message |

## ⚙️ Setup Instructions
### Prerequisites
-n8n installed (cloud or self-hosted)
-Google account with Sheets access
-Google Sheets credentials configured in n8n

### Steps to Import & Run
 **Clone this repository**
 ```bash
 git clone https://github.com/yourusername/conditional-form-n8n.gitcd conditional-form-n8n
```

**Import the workflow into n8n**
   - Open your n8n dashboard
   - Click **"Import Workflow"**
   - Upload the `form submission-if condition-googlesheet.json` file from this repo
     
**Configure Credentials**
   - Add your Gmail OAuth2 credentials
   - Add your Google Sheets OAuth2 credentials
   - Update the **To** email address in Gmail nodes

**Create 2 sheets:**
- `Support Requests`
- `General Requests`
-Add headers: `Name | Email | Category | Message`

**Activate the Workflow**
   - Click **"Publish"** in n8n
   - Toggle the workflow to **Active**
   - Copy the Production Form URL
   - Share the form URL on your website

## 🧪 Testing

To test the workflow:
1.Open the form URL
2.Submit with different categories
3. **Support** → Stored in Support Sheet
4. **Sales** → Stored in General Sheet
5. **General** → Stored in General Sheet
6.Verify data in Google Sheets

## 🧠 Skills Demonstrated

-Conditional logic using IF node
-Workflow branching
-Data routing
-Google Sheets integration
-No-code automation

## 🔮 Future Improvements

- Add email notifications
- Integrate Slack/Telegram alerts
- Add more conditions
- Build analytics dashboard
- Add AI-based routing

**Fahisa Pallikkattil**
- GitHub: [@https://github.com/fahisapallikkattil]
- Email: getfahisa@gmail.com

📄 License
This project is licensed under the MIT License.
See the LICENSE file for details.

🤝 Contributing
Contributions are welcome!
Feel free to open issues or submit pull requests.

⭐ If you found this project helpful, please give it a star!
