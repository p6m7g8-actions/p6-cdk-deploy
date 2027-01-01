# p6m7g8-actions/p6-cdk-deploy

- [p6m7g8-actions/p6-cdk-deploy](#p6m7g8-actionsp6-cdk-deploy)
  - [Usage](#usage)

## Usage

```yaml
      - name: CDK Build and Deploy
        uses: p6m7g8-actions/p6-cdk-deploy@main
        with:
          aws_region: ${{ secrets.CDK_DEPLOY_REGION }}
          aws_role: ${{ secrets.AWS_ROLE }}
          aws_session_name: ${{ secrets.AWS_SESSION_NAME }}
          cdk_deploy_account: ${{ secrets.CDK_DEPLOY_ACCOUNT }}
          cdk_deploy_region: ${{ secrets.CDK_DEPLOY_REGION }}
```
