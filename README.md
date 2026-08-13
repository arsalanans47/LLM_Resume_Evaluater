# LLM Resume Evaluater

An AI-powered resume screening pipeline that compares candidate resumes against a job description and ranks candidates by match score.

This project uses:
- Groq LLM API for structured extraction and matching
- Pydantic schemas for strict JSON validation
- pypdf and python-docx for resume text extraction

## Project Structure

```text
LLm_Resume_Evaluater.py
pyproject.toml
README.md
README.mmd
resumes/
src/
	llm_resume_evaluater/
		__init__.py
```

## End-to-End Flow

```mermaid
flowchart TD
		A[HR provides Job Description text] --> B[LLM extracts JD into JobD JSON]
		B --> C[Validate with Pydantic JobD schema]

		C --> D[Iterate files in resumes/]
		D --> E{File type}
		E -->|PDF| F[Extract text via pypdf]
		E -->|DOCX| G[Extract text via python-docx]

		F --> H[LLM parses resume into Resume JSON]
		G --> H
		H --> I[Validate with Pydantic Resume schema]

		I --> J[final_score compares JobD vs Resume]
		J --> K[LLM returns MatchResult JSON]
		K --> L[Validate with MatchResult schema]

		L --> M[Collect score and details]
		M --> N[Sort all candidates by score desc]
		N --> O[Print Top 2 and Worst 2]
```

## Part-wise Design

### Part 1: Job Description to JSON
- Input: Raw job description text
- Output schema: `JobD`
- Fields:
	- `role`
	- `required_skills`
	- `preferred_skills`
	- `minimum_experience`
	- `education_requirements`
	- `responsibilities`

### Part 2: Resume Schema
- `Experience` model for per-role information
- `Resume` model for candidate profile and history
- Strong schema validation ensures predictable downstream scoring

### Part 3: Resume Reader (PDF/DOCX)
- `read_pdf(file_path)` uses `PdfReader` from pypdf
- `read_docx(file_path)` uses `Document` from python-docx
- `read_resume(file_path)` routes by extension (`.pdf`, `.docx`)

### Part 4: Resume Parser to JSON
- Function: `parse_resume(resume_text)`
- Uses LLM prompt engineering to map varied resume section headings to a normalized schema
- Returns validated `Resume` object

### Part 5: MatchResult + Final Score
- `MatchResult` schema:
	- `score` (0 to 100 expected)
	- `details` (comparison summary)
- `final_score(job, resume)` sends structured JD + resume to the LLM
- Returns validated match output and verdict data

## Data Models Overview

```mermaid
classDiagram
		class JobD {
			<<Job Requirements>>
			+str role
			+list~str~ required_skills
			+list~str~ preferred_skills
			+float? minimum_experience
			+list~str~ education_requirements
			+list~str~ responsibilities
		}

		class Resume {
			<<Candidate Profile>>
			+str? name
			+str? email
			+str? phone
			+float? total_experience
			+list~str~ skills
			+list~str~ education
			+list~str~ projects
			+list~str~ certifications
		}

		class Experience {
			<<Work History>>
			+str? company
			+str? role
			+str? duration
			+str? description
			+list~str~ skills_used
		}

		class MatchResult {
			<<Evaluation Output>>
			+float score
			+dict details
		}

		Resume "1" *-- "0..*" Experience : contains
		JobD "1" ..> "1" MatchResult : contributes to
		Resume "1" ..> "1" MatchResult : contributes to
```

## Run Locally (After Clone)

### 1. Clone the repository

```bash
git clone <repo-url>
cd LLM_Resume_Evaluater
```

### 2. Create a virtual environment

```bash
uv venv --python 3.14
```

You can use any Python version available on your machine. The project currently requires Python 3.14 or higher.

### 3. Activate the environment (PowerShell)

```bash
.\.venv\Scripts\activate.ps1
```

### 4. Install dependencies

```bash
uv sync
```

Note: After cloning, use `uv sync` instead of `uv add`. `uv add` is only for adding new packages to the project.

### 5. Configure environment variables
Create a `.env` file in project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 6. Add resumes
Put candidate resumes in the `resumes/` folder.
Supported formats:
- `.pdf`
- `.docx`

### 7. Run the project

```bash
python LLm_Resume_Evaluater.py
```

The script will:
- Parse the job description into structured JSON
- Parse each resume into structured JSON
- Compute a match score per candidate
- Print top 2 and worst 2 candidates

## Output Logic

```mermaid
flowchart LR
		A[All candidate results] --> B[Sort by score descending]
		B --> C[Top 2]
		B --> D[Worst 2]
		C --> E[Print name, score, details]
		D --> F[Print name, score, details]
```

## Dependencies (from pyproject)
- `groq`
- `pydantic`
- `pypdf`
- `python-docx`
- `python-dotenv`
- `docx`

## Current Notes
- The job description is currently hardcoded in the script.
- You can use the LLM model of your choice.
- The script pauses between API calls with `time.sleep(5)` to avoid burst traffic and reduce the risk of DoS-like request behavior.

## Future Improvements
- Add a frontend application so users can upload resumes and job descriptions from a browser interface
- Integrate the frontend with a backend service/API so the app can process requests end-to-end from the UI
- Show each candidate's resume matching percentage with the job description directly in the frontend dashboard
- Keep the service simple for free users by allowing only 3 resume evaluations per day per IP address, with usage resets the next day
- Monitor daily usage by IP address to enforce the free-tier limit without requiring user authentication for basic users
- Offer a paid subscription plan for users who want unlimited or higher-volume access beyond the free daily limit
- Require authentication only for subscribed users who access premium features or higher usage beyond the free daily quota
- Add JSON export for candidate rankings
- Add retry/backoff for API reliability
- Add unit tests for parsers and scoring pipeline
- Convert script into a reusable package entrypoint
- Deploy the product to a cloud platform so it is accessible to users online
- Add CI/CD pipeline for automated testing and deployment
