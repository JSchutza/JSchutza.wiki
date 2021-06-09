-----------------------------------------------------------
# Users
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| email          | string(255)   | not null, unique      |
| hashed_password| string(255)   | not null,             |
| avatar         | text          | not null,             |
| firstname      | string(255)   | not null,             |
| lastname       | string(255)   | not null,             |
| jobtitle       | text          | not null,             |
| about_text     | text          | not null,             |
| github_link    | text          | not null,             |
| linkedin_link  | text          | not null,             |

-----------------------------------------------------------
# Resumes
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| user_id        | int           | not null, FK          |
| skill_id       | int           | not null, FK          |
| project_id     | int           | not null, FK          |
| experience_id  | int           | not null, FK          |
| education_id   | int           | not null, FK          |


-----------------------------------------------------------
# Skills
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| title          | text          | not null              |
| percentage     | float         | allow null            |

-----------------------------------------------------------
# Projects
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| project_name   | text          | not null              |
| project_img    | text          | not null              |
| description    | text          | not null              |
| live_link      | text          | not null              |
| github_link    | text          | not null              |
| used_tech      | text          | not null              |
| bulletpoint_id | int           | not null, FK          |

-----------------------------------------------------------
# Experiences
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
|bulletpoint_id  | int           | not null, FK          |
| title          | text          | not null              |
| company_name   | text          | not null              |
| start_date     | datetime      | not null              |
| end_date       | datetime      | not null              |

-----------------------------------------------------------
# Educations
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| title          | text          | not null,             |
|instutution_name| text          | not null,             |
| start_year     | datetime      | not null              |
| end_year       | datetime      | not null              |

-----------------------------------------------------------
# Bulletpoints
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| description    | text          | not null,             |

