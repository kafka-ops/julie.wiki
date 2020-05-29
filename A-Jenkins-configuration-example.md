A common execution platform for a gitops approach is Jenkins. This is page we summary an example pipeline for the Kafka topology builder:

## The verification / pull request check pipeline

```bashpipeline {

    agent {
      docker { image 'purbon/kafka-topology-builder:latest' }
    }

   stages {
      stage('verify-replication-factor') {
          steps {
              sh 'checks/verify-replication-factor.sh ${TopologyFiles} 3'
          }
      }
      stage('verify-num-of-partitions') {
          steps {
              sh 'checks/verify-num-of-partitions.sh ${TopologyFiles} 12'
          }
      }
   }
   post {
     success {
     withCredentials([string(credentialsId: 'my-github', variable: 'GITHUB_TOKEN')]) {
        sh './post-hook-success.sh'
      }
     }
     failure {
        withCredentials([string(credentialsId: 'my-github', variable: 'GITHUB_TOKEN')]) {
          sh './post-hook-failure.sh'
        }
     }
   }
}
```

## The execution pipeline, or how changes are pushed to the cluster 

```bash
pipeline {

    agent {
      docker { image 'purbon/kafka-topology-builder:latest' }
    }

   stages {
      stage('verify-replication-factor') {
         steps {
             sh 'checks/verify-replication-factor.sh ${TopologyFiles} 3'
         }
      }
      stage('verify-num-of-partitions') {
         steps {
            sh 'checks/verify-num-of-partitions.sh ${TopologyFiles} 12'
         }
      }
      stage('run') {
          steps {
              withCredentials([usernamePassword(credentialsId: 'confluent-cloud	', usernameVariable: 'CLUSTER_API_KEY', passwordVariable: 'CLUSTER_API_SECRET')]) {
                sh './demo/build-connection-file.sh > topology-builder.properties'
              }
              sh 'kafka-topology-builder.sh  --brokers ${Brokers} --clientConfig topology-builder.properties --topology ${TopologyFiles}'
          }
      }
   }
}
```