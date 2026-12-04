@Library('zdt-ci-tools') _

runPipeline(
  [
    registry: 'public.ecr.aws/zero-downtime',
    needBuilder: true,
    scanFail: false,
    notify: [ tag: 'ci' ],
    stages: [
      'prepare',
        [id: 'update-lock', name: 'Update Lock',
        when: { ctx -> ctx.isPR && ctx.trusted },
        run: { ctx -> stagesLibrary.updateLock(ctx) }],
      'setVersion',
      'lint',
      'build',
      'test',
      'buildContainer',
      'scanContainer',
      'pushContainer',
      'cleanContainer',
      'releaseNotes',
    ],
  ],
  stagesLibrary.defaults(),
)
