# Social Media Auto Poster

This project is a **Flask-based web application** that allows users to upload images or text captions and automatically post them to **Facebook Pages** or **Instagram Business Accounts** using the **Facebook Graph API** and **Imgur API for image hosting**.

---

### Features
- Post **text-only updates** to Facebook Pages.
- Post **images with captions** to Facebook Pages.
- Post **images with captions** to Instagram Business Accounts (via Facebook Graph API).
- Image upload, resizing (1080x1350 for Instagram compatibility).
- Integration with **Imgur API** for temporary image hosting before posting.

---

### Tech Stack
- **Python 3**
- **Flask** (Web framework)
- **Requests** (HTTP requests to Facebook/Instagram APIs)
- **Pillow (PIL)** (Image processing and resizing)
- **PyImgur** (Uploading images to Imgur)
- **Facebook Graph API** (Posting content to Facebook & Instagram)

---

### Installation

1. Clone the repository:
2. Create a virtual environment and install dependencies: 
    python3 -m venv venv
    source venv/bin/activate # On Linux/Mac
    venv\Scripts\activate # On Windows
3. Create a `requirements.txt` file (if not present) with:
    Flask
    requests
    pyimgur
    pillow

---

### Configuration

1. **Facebook Page Setup**  
- Get a **Page ID** and **Page Access Token** from the [Meta for Developers](https://developers.facebook.com/) dashboard.  
- Replace the placeholders in the code:
  ```
  page_id_1 = 123456789
  facebook_access_token_1 = "YOUR_PAGE_ACCESS_TOKEN"
  ```

2. **Instagram Setup (via Facebook Graph API)**  
- Link your Instagram Business account to a Facebook Page.  
- Get your **Instagram User ID** and **Access Token** from the Graph API Explorer.  
- Replace in code:
  ```
  post_url = 'https://graph.facebook.com/v10.0/{insta_user_id}/media'
  access_token = "YOUR_INSTAGRAM_ACCESS_TOKEN"
  ```

3. **Imgur API Setup**  
- Create an app at [Imgur API](https://api.imgur.com/oauth2/addclient).  
- Get your **Client ID**.  
- Replace in code:
  ```
  im = pyimgur.Imgur("YOUR_IMGUR_CLIENT_ID")
  ```

4. Create a `templates/index.html` file with a form:
  <form method="POST" enctype="multipart/form-data"> <input type="text" name="caption" placeholder="Enter caption" required><br> <input type="file" name="file"><br> <select name="venue"> <option value="insta">Instagram</option> <option value="fb">Facebook</option> </select><br> <button type="submit">Post</button> </form>
  


pip install -r requirements.txt

