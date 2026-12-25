# Khidma (خدمة)

**Khidma** is an Android application designed to connect workers with people and businesses looking for help with daily jobs in Morocco.

The platform makes it easier to find work opportunities, publish job offers, communicate through a simple marketplace experience, and manage the work process from application to completion.

## About the Project

Finding reliable daily work opportunities can be difficult. Khidma aims to make this process easier by providing a digital platform where employers can publish jobs and workers can discover and apply for opportunities.

The application is designed with simplicity and accessibility in mind, particularly for users who may not be familiar with complex digital platforms.

## Main Features

### Job Marketplace
- Browse available job opportunities.
- Publish job offers.
- Search and discover jobs.
- View job details, requirements, and compensation.
- Manage published jobs.

### Worker and Employer Profiles
- User profiles and profile images.
- Worker and employer roles.
- Profile verification.
- Manage account information.

### Applications and Job Management
- Apply for available jobs.
- Manage applications.
- Track job progress and status.
- Manage completed jobs.

### Notifications
- Receive notifications about relevant activities.
- Access notification details.

### Reviews and Trust
- Reviews and ratings.
- Verification workflows.
- Features designed to support trust between workers and employers.

### Administration
- Admin dashboard.
- User management.
- Staff management.
- Administrative tools and moderation features.

### Language Support
- Arabic interface with RTL support.
- English interface.

## Technology Stack

| Component | Technology |
|---|---|
| Platform | Android |
| Programming Language | Kotlin |
| UI Framework | Jetpack Compose |
| UI Components | Material 3 |
| Backend | Supabase |
| Database | PostgreSQL |
| Backend Communication | Supabase REST API |
| JSON Processing | org.json |
| Build System | Gradle |

## Application Information

| Property | Value |
|---|---|
| Application Name | Khidma |
| Arabic Name | خدمة |
| Package Name | `ma.khedma` |
| Platform | Android |
| Latest Release | 1.3.0 |
| Version Code | 8 |
| Distribution | Free |

## Project Structure

The project follows an Android application structure:

```text
project/
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── ma/
│           │       └── khedma/
│           ├── res/
│           └── AndroidManifest.xml
├── supabase/
│   ├── migrations/
│   └── ...
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Getting Started

### Requirements

- Android Studio.
- JDK 17.
- Android SDK.
- Git.

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd project
```

Replace `YOUR_REPOSITORY_URL` with the actual GitHub repository URL.

### Build the Debug APK

```bash
./gradlew :app:assembleDebug
```

### Build the Release APK

```bash
./gradlew :app:assembleRelease
```

The generated APK files are located in:

```text
app/build/outputs/apk/debug/
app/build/outputs/apk/release/
```

## Backend Configuration

Khidma uses Supabase for backend services.

Before running your own deployment:

1. Create a Supabase project.
2. Configure the application using the required Supabase project URL and publishable/anonymous key.
3. Review the SQL schema and migration files in `supabase/`.
4. Apply the required migrations in the correct order.
5. Configure any additional authentication providers required by your deployment.

**Security Notice:**

Never commit private credentials, service-role keys, passwords, signing keystores, or other sensitive configuration files to a public repository.

## Releases

Download the latest Android APK from the repository's GitHub Releases section.

Each release should include its version number and release notes.

## Project Status

Khidma is under active development. Features and improvements may be introduced in future releases.

## Developer

**Developed by:** Said Boutayeb,youssef ograme,tatbat ali

## License

All rights reserved unless a license is explicitly provided in this repository.
