Mobyle support containerization of the jobs.

Container is defined in service description:

                  'containers': [{'type': 'docker',
                                  'id': 'image identifier of Docker image',
                                  'url': 'Docker url to pull image'}]

Example:

                  'containers': [{'type': 'docker',
                                  'id': 'ae0c2d0bdc10',
                                  'url': 'docker-sample.genouest.org/centos7'}]


Job directory is mounted at same location in the image. Job command is exectuted as root in the image, with a workdir set to the job directory.

A job container is limited in RAM and CPU as per specified in job routing. Containerization is not specific to a local execution, it works on any system.

Requirements:

Docker must be installed on nodes where job will be executed

Mobyle user must be sudoer on docker with "no password" grant.


