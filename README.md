# Nov-CICD-2026
This Repo I will include the Docker, K8s, Terraform and CICD pipeline

# Without Docker CI Pipeline

# build-test:
  #   name: Build and Test
  #   runs-on: ubuntu-latest

  #   steps:
  #     - name: Checkout Code
  #       uses: actions/checkout@v6

  #     - name: Setup NodeJS
  #       uses: actions/setup-node@v6
  #       with:
  #         node-version: 20

  #     - name: Install Dependencies
  #       working-directory: inferno-app
  #       run: npm install

  #     # -- nedd to be checked the Run Test part ###
  #     # - name: Run Test
  #     #   working-directory: inferno-app
  #     #   run: npm test -- --watchAll=false
