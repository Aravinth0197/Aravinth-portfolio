# EmailJS Setup Guide for Your Portfolio Website

## 🎯 What We've Set Up

Your contact form is now fully functional with EmailJS! Here's what you need to do to make it work:

## 📋 Step-by-Step Setup

### 1. Sign Up for EmailJS
- Go to [https://www.emailjs.com/](https://www.emailjs.com/)
- Click "Sign Up" and create a free account
- Verify your email address

### 2. Create an Email Service
- In your EmailJS dashboard, go to "Email Services"
- Click "Add New Service"
- Choose your email provider (Gmail, Outlook, etc.)
- Follow the setup instructions
- **Copy the Service ID** (you'll need this)

### 3. Create an Email Template
- Go to "Email Templates" in your dashboard
- Click "Create New Template"
- Design your email template with these variables:
  - `{{from_name}}` - Sender's full name
  - `{{from_email}}` - Sender's email
  - `{{subject}}` - Email subject
  - `{{message}}` - Email message
  - `{{to_name}}` - Your name (Aravinth)
- **Copy the Template ID** (you'll need this)

### 4. Get Your Public Key
- Go to "Account" → "API Keys"
- **Copy your Public Key**

### 5. Update Your Configuration
- Open `src/config/emailjs.ts`
- Replace the placeholder values with your actual IDs:

```typescript
export const emailjsConfig = {
  serviceId: 'your_actual_service_id_here',
  templateId: 'your_actual_template_id_here',
  publicKey: 'your_actual_public_key_here',
};
```

## ✨ Features You Now Have

- ✅ **Real Email Sending** - No more fake forms!
- ✅ **Form Validation** - Required fields and email format checking
- ✅ **Loading States** - Shows "Sending..." while processing
- ✅ **Success/Error Messages** - Clear feedback for users
- ✅ **Form Reset** - Clears form after successful submission
- ✅ **Professional Templates** - Customizable email layouts

## 🚀 How It Works

1. **User fills out form** on your website
2. **Form validates** all required fields
3. **EmailJS sends email** to your inbox
4. **User gets confirmation** message
5. **Form resets** for next use

## 💰 Pricing

- **Free Tier**: 200 emails/month
- **Paid Plans**: Start at $15/month for more emails
- **Perfect for portfolios**: Free tier is usually sufficient

## 🔧 Troubleshooting

### Common Issues:
- **"Service not found"** → Check your Service ID
- **"Template not found"** → Check your Template ID
- **"Invalid key"** → Check your Public Key
- **Emails not sending** → Verify your email service setup

### Testing:
- Use the EmailJS dashboard to test your setup
- Send a test email to yourself first
- Check your spam folder if emails don't arrive

## 🎉 You're All Set!

Once you complete these steps, your contact form will send real emails to your inbox. Visitors can now actually contact you through your portfolio website!

**Need help?** EmailJS has great documentation and support.
