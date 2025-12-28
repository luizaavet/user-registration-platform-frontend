User Registration Platform

Frontend application for the User Registration Platform, built with Angular 20+, TypeScript 5+, and Angular Material. Implements a multi-step user registration flow with full form validation, state management, and API integration.

Used Stack

	1.Angular 20+ (Standalone Components, Angular Signals)
	2.TypeScript 5+
	3.Angular Material 20+ (M3 Design)
	4.NgRX Store / Signals for state management
	5.RxJS for reactive streams
	6.SCSS for styling

Key Features

	Multi-Step Registration Flow
	Personal Info, Professional, Preferences, Verification, Completion
	Stepper navigation with linear flow and clickable completed steps
	Form validation at field and step level
	Async validation for email uniqueness

State Management
	Centralized state using NgRX Store
	Persistent draft in localStorage

API Integration

	Fetch reference data: job titles, industries, skills, career goals, timezones
	Submit registration via backend API (POST /api/registrations)
	Validate email via API (POST /api/validate/email)

API Endpoints Used
	Method	Endpoint	Purpose
	GET	/api/reference/job-titles	
	GET	/api/reference/industries	
	GET	/api/reference/skills	
	GET	/api/reference/career-goals	
	GET	/api/reference/timezones	
	POST	/api/validate/email	
	POST	/api/registrations	
	
Setup Instructions

Prerequisites
	Node.js 20+
	Angular CLI

Backend running locally (via Docker)

Installation
	1. Clone frontend repository
		git clone git@github.com:luizaavet/user-registration-platform-frontend.git
		
	2. cd user-registration-platform-frontend

	3. npm install

Development Server
	Start frontend dev server
	
	ng serve


FRontend URL: http://localhost:4200

Ensure backend is running at http://localhost:3000/api