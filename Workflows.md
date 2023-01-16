- uses: actions/cache@v2
        id: cache-build
        with:
          path: ./*
          path: |
            ./*
            !./.git
          key: ${{ github.sha }}

  lint:
@@ -63,7 +65,9 @@ jobs:
      - uses: actions/cache@v2
        id: restore-build
        with:
          path: ./*
          path: |
            ./*
            !./.git
          key: ${{ github.sha }}
      - run: ./scripts/check-manifests.js
      - run: yarn lint
@@ -75,29 +79,44 @@ jobs:
    env:
      NEXT_TELEMETRY_DISABLED: 1
    steps:
      - uses: actions/checkout@v2
        if: ${{needs.build.outputs.docsChange != 'docs only change'}}

           - name: tune linux network
        if: ${{needs.build.outputs.docsChange != 'docs only change'}}
        run: sudo ethtool -K eth0 tx off rx off

      - uses: actions/cache@v2
        if: ${{needs.build.outputs.docsChange != 'docs only change'}}
        id: restore-build
        with:
          path: ./*
          path: |
            ./*
            !./.git
          key: ${{ github.sha }}

      - uses: actions/download-artifact@v2
        if: ${{needs.build.outputs.docsChange != 'docs only change'}}
        with:
          name: next-swc-binaries
          path: packages/next/build/swc/dist

      # Only check linux build for now, mac builds can sometimes be different even with the same code
      - run: |
          mv ./packages/next/build/swc/dist/next-swc.linux-x64-gnu.node \
            ./packages/next/native/next-swc.linux-x64-gnu.node
        if: ${{needs.build.outputs.docsChange != 'docs only change'}}
