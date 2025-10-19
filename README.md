# EduQuest - Real-Time Educational Opportunities Platform

A comprehensive platform that scrapes real-time data for hackathons, scholarships, courses, and internships, with application tracking and status monitoring.

## 🚀 Features

### Real-Time Data Scraping
- **Hackathons**: Scrapes from Devpost, MLH, and Hackathon.com
- **Scholarships**: Scrapes from Scholarships.com and Fastweb
- **Courses**: Scrapes from Coursera and edX
- **Internships**: Scrapes from LinkedIn and Indeed

### Application Tracking
- Track application status (applied, in_progress, accepted, rejected)
- Application timeline with detailed progress
- Success rate analytics
- Automatic status checking

### Smart Features
- Daily automated scraping (6 AM daily)
- Real-time search and filtering
- Trending opportunities based on application count
- Wishlist functionality
- Application statistics and analytics

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Backend Setup

1. **Navigate to server directory:**
   ```bash
   cd server
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables:**
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/eduquest
   NODE_ENV=development
   ```

5. **Start MongoDB** (if using local):
   ```bash
   mongod
   ```

6. **Start the backend server:**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Navigate to project root:**
   ```bash
   cd ..
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables:**
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   ```

5. **Start the frontend:**
   ```bash
   npm start
   ```

## 📊 API Endpoints

### Opportunities
- `GET /api/opportunities/:type` - Get opportunities by type
- `GET /api/opportunities/recent/:type` - Get recent opportunities
- `GET /api/opportunities/trending/:type` - Get trending opportunities
- `GET /api/opportunities/search/:type` - Search opportunities

### Applications
- `POST /api/applications/track` - Track new application
- `GET /api/applications/user/:userId` - Get user applications
- `PUT /api/applications/:id/status` - Update application status
- `GET /api/applications/stats/:userId` - Get application statistics
- `POST /api/applications/:id/check-status` - Check application status
- `GET /api/applications/:id/timeline` - Get application timeline

### Scraping
- `POST /api/scraping/trigger` - Trigger manual scraping
- `GET /api/scraping/status` - Get scraping status

## 🔄 Data Sources

### Hackathons
- **Devpost**: https://devpost.com/hackathons
- **MLH**: https://mlh.io/seasons/2024/events
- **Hackathon.com**: Various hackathon listings

### Scholarships
- **Scholarships.com**: https://www.scholarships.com
- **Fastweb**: Various scholarship databases

### Courses
- **Coursera**: https://www.coursera.org/browse/computer-science
- **edX**: Various course platforms

### Internships
- **LinkedIn**: https://www.linkedin.com/jobs/search
- **Indeed**: Various internship platforms

## 📈 Application Tracking

### Status Types
- **applied**: Initial application submitted
- **in_progress**: Application under review
- **accepted**: Application accepted
- **rejected**: Application not selected
- **withdrawn**: Application withdrawn

### Timeline Events
- Application submission
- Organization response
- Interview scheduling
- Final decision

## 🎯 Usage

### For Users
1. **Browse Opportunities**: Visit different categories (Hackathons, Scholarships, etc.)
2. **Apply**: Click "Apply Now" to be redirected to the official application page
3. **Track**: Your application is automatically tracked when you apply
4. **Monitor**: Check application status and timeline in your profile
5. **Wishlist**: Save interesting opportunities for later

### For Developers
1. **Manual Scraping**: Trigger scraping via API or admin panel
2. **Custom Sources**: Add new scraping sources in `scrapingController.js`
3. **Status Updates**: Implement real status checking for specific organizations
4. **Analytics**: Extend application tracking with custom metrics

## 🔧 Configuration

### Scraping Schedule
- **Daily**: Automatic scraping at 6 AM
- **Manual**: Trigger via API endpoint
- **Selective**: Scrape specific types only

### Data Retention
- **Active Opportunities**: Only show opportunities with future deadlines
- **Application History**: Keep all application data for analytics
- **Scraping Logs**: Track scraping performance and errors

## 🚨 Important Notes

### Legal Considerations
- Respect robots.txt files
- Implement rate limiting
- Follow website terms of service
- Consider using official APIs where available

### Performance
- Scraping is resource-intensive
- Implement proper error handling
- Use headless browsers efficiently
- Cache results when possible

### Data Accuracy
- Scraped data may be incomplete
- Verify information from official sources
- Regular validation of scraped data
- User feedback for data quality

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Add new scraping sources
4. Implement application tracking features
5. Submit a pull request

## 📝 License

MIT License - see LICENSE file for details

## 🆘 Support

For issues and questions:
- Create an issue on GitHub
- Check the documentation
- Review the API endpoints
- Test with the provided examples

---

**Note**: This system scrapes real-time data from various sources. Always verify information from official sources before making decisions based on scraped data. "# last_eduquest" 
"# last_eduquest" 
"# last_eduquest" 
