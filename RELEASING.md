## Release & Publishing

1. **Commit the release changes and create an annotated Git tag**:

    ```sh
    git commit -m "Bump version to X.Y.Z"
    git tag -a vX.Y.Z -m "Release vX.Y.Z"
    ```

2. **Push the commit and tags to GitHub**:

    ```sh
    git push origin main --tags
    ```

    *(Tip: `git push --follow-tags` pushes only annotated tags reachable from the pushed commits.)*

