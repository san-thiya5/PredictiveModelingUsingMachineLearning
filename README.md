# PredictiveModelingUsingMachineLearning
import org.kohsuke.github.GHRepository;
import org.kohsuke.github.GitHub;
import org.kohsuke.github.GitHubBuilder;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.util.HashMap;
import java.util.Map;

public class MLProjectUploader {

    // Configuration constants
    private static final String OAUTH_TOKEN = "YOUR_GITHUB_PERSONAL_ACCESS_TOKEN";
    private static final String REPO_NAME = "Predictive-Modeling-ML";
    private static final String REPO_DESCRIPTION = "Supervised learning project featuring Linear Regression, Decision Trees, and performance evaluation.";

    public static void main(String[] args) {
        try {
            // Initialize connection to GitHub
            GitHub github = new GitHubBuilder().withOAuthToken(OAUTH_TOKEN).build();
            String username = github.getMyself().getLogin();
            System.out.println("Authenticated as: " + username);

            // Fetch or create the ML repository
            GHRepository repository = getOrCreateRepository(github, username, REPO_NAME, REPO_DESCRIPTION);

            // Define the local files and where they should go on GitHub
            // Key = Local File Path, Value = Target Path on GitHub Repository
            Map<String, String> filesToUpload = new HashMap<>();
            filesToUpload.put("src/predictive_model.py", "scripts/predictive_model.py");
            filesToUpload.put("output/confusion_matrix.png", "visualizations/confusion_matrix.png");
            filesToUpload.put("output/roc_curve.png", "visualizations/roc_curve.png");

            // Process and upload each file
            for (Map.Entry<String, String> entry : filesToUpload.entrySet()) {
                uploadFileToRepository(repository, entry.getKey(), entry.getValue());
            }

            System.out.println("All project files uploaded successfully.");
            System.out.println("Repository Link: " + repository.getHtmlUrl());

        } catch (IOException e) {
            System.err.println("Error executing GitHub actions: " + e.getMessage());
            e.printStackTrace();
        }
    }

    /**
     * Looks up the repository or creates it if it does not exist.
     */
    private static GHRepository getOrCreateRepository(GitHub github, String username, String repoName, String description) throws IOException {
        try {
            GHRepository repo = github.getRepository(username + "/" + repoName);
            System.out.println("Target repository already exists: " + repoName);
            return repo;
        } catch (IOException e) {
            System.out.println("Repository not found. Creating a new repository: " + repoName);
            return github.createRepository(repoName)
                    .description(description)
                    .private_(false) 
                    .create();
        }
    }

    /**
     * Reads and pushes a file to the GitHub repository path.
     */
    private static void uploadFileToRepository(GHRepository repository, String localPath, String githubPath) {
        try {
            File file = new File(localPath);
            if (!file.exists()) {
                System.out.println("Skipping file (Not found locally): " + localPath);
                return;
            }

            byte[] fileContent = Files.readAllBytes(file.toPath());
            String commitMessage = "Add or update " + githubPath.substring(githubPath.lastIndexOf('/') + 1);

            System.out.println("Uploading " + localPath + " -> " + githubPath);
            
            repository.createContent()
                    .path(githubPath)
                    .content(fileContent)
                    .message(commitMessage)
                    .commit();

        } catch (IOException e) {
            System.err.println("Failed to upload " + localPath + ": " + e.getMessage());
        }
    }
}
