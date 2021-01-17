## How to commit a code change in to a main branch. 
  
`pipeline {`
    `agent any`
    `stages {`
        `stage('git init'){`
            `steps{`
                `sh 'git config user.name "mrityunia"'`
                `sh 'git config user.email "mchowdhury891@outlook.com"'`
                `sh 'git remote -v'`
            `}`
        `}`
        `stage('Checkout') {`
            `steps {`
               `checkout([$class: 'GitSCM', branches: [[name: 'main']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: 'GIT_USER', url: 'https://github.com/mrityunia/automation-pipe']]])`
            `}`
        `}`
        `stage('Open Index file'){`
            `steps{`
                `sh 'ls'`
                `script{`
                    
                `if(fileExists ('README.md'))`
                `{`
                   `readFile 'README.md'`
                   `sh 'cat README.md'`
                   `sh "sed -i 's/other/something/g' README.md"`
                    `sh 'cat README.md'`
                   `sh "sed -i 's/something/other+${env.BUILD_NUMBER}/g' README.md"`
                    `echo '---------------'`
                     `sh 'cat README.md'`
                `}else{`
                    `echo 'File does not exist'`
                `}`
                `}`
            `}`
        `}`
        `stage('git commit'){`
            `steps{`
                `echo 'git commit'`
                `sh 'git add *'`
                `sh 'git commit -m "Commit message"'`
            `}`
        `}`
        `stage('git push'){`
            `steps{`
                `sh 'git remote show origin'`
                `echo 'git push'`
               `// sh 'git push origin main'`
                `withCredentials([usernamePassword(credentialsId: 'GIT_USER', passwordVariable: 'GIT_PASSWORD', usernameVariable: 'GIT_USERNAME')]) {`
                `sh('git push https://${GIT_USERNAME}:${GIT_PASSWORD}@github.com/mrityunia/automation-pipe.git HEAD:main')`
                   `}`
                   
            `}`
        `}`
    `}`
`}`
