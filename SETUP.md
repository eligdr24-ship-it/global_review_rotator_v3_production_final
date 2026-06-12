# Setup Guide

1. Extract this ZIP.
2. Upload all files to GitHub at the top level.
3. Create a Render Web Service.
4. Use Node runtime.
5. Build Command: `npm install`
6. Start Command: `npm start`
7. Add environment variables:
   - `ADMIN_PASSWORD=your-password`
   - `DATA_DIR=/opt/render/project/src/data`
8. Add Render Persistent Disk with mount path:
   - `/opt/render/project/src/data`
9. Deploy.
10. Open `/admin`, log in, and upload your Excel file.
