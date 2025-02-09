# Glossary for Armbian Config

## GHA (GitHub Actions)
**Definition**: A CI/CD service provided by GitHub to automate workflows directly in the GitHub repository.  
**Example Usage**:
- Found in `.github/workflows/labels-from-yml.yml`:
  ```yaml
  name: Sync Labels from YAML
  run-name: Sync Labels from YML on ${{ github.event_name }}