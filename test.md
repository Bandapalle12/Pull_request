  create-environment:
    runs-on: ubuntu-latest
    steps:
      # Step 1: Checkout the repository
      - name: Checkout Code
        uses: actions/checkout@v3

      # Step 2: Set Environment Name
      - name: Set Environment Name
        id: set-environment
        run: |
          PR_NUMBER=${{ github.event.pull_request.number }}
          echo "environment-name=pr-${PR_NUMBER}" >> $GITHUB_ENV

      # Step 3: Simulate Deployment
      - name: Deploy Application
        env:
          DEPLOY_ENV: ${{ env.environment-name }}
        run: |
          echo "Deploying application to environment: $DEPOY_ENV"
          # Add actual deployment commands here (optional)

