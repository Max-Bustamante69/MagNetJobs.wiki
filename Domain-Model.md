# **Domain Model Page**

## 1. **Overview:** 
The Domain Model provides a detailed representation of the core entities in MagNetJobs, such as Users, Jobs, and Companies, along with their relationships.
## 2. **Class Diagram:**
 A UML diagram showing how the entities in MagNetJobs are related. The diagram includes:
   - **User:** Attributes (name, email, role), methods (createProfile, applyForJob), relationships (many-to-many with Jobs, one-to-many with Companies).
   - **Job:** Attributes (title, description, company), methods (postJob, editJob), relationships (many-to-many with Users).
   - **Company:** Attributes (name, industry, size), methods (createCompanyProfile), relationships (one-to-many with Users, one-to-many with Jobs).
   - **Interaction:** Attributes (type, content), methods (sendMessage, postInForum), relationships (many-to-many with Users).
## 3. **Entity Descriptions:** 
Each entity is described in detail, including its attributes, methods, and how it interacts with other entities.
   - **User:** Represents a person using the platform, either as a job seeker, employer, or networker.
   - **Job:** Represents a job posting created by a company or employer.
   - **Company:** Represents an organization that posts jobs and interacts with job seekers.
   - **Interaction:** Represents the various ways users can communicate and interact on the platform.

**Navigation:** Link back to the Main Page and Vision Model.

---