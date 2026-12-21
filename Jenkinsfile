@Library('zdt-ci-tools') _

runPipeline([
    registry:    'public.ecr.aws/zero-downtime',
    needBuilder: true,
    scanFail:    false,
    notify:      [tag: 'ci'],
    stages: [
        'prepare', 'updateLock', 'setVersion', 'lint', 'build', 'test',
        'buildContainer', 'scanContainer', 'pushContainer', 'cleanContainer',
    ],
])
