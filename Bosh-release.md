[Create Release BOSH ardo_app](https://bosh.io/docs/create-release/)

- Instructions for run
    - To create the release directory, navigate into the workspace where you want t* he release to be, and run the command
       <pre><code>bosh init-release --dir bosh-tutorial-deployment --git</code></pre>
      --git option is additional, it's for initializing a git repository.  
      You can download the ardo_app from [here](https://gist.github.com/antonsoroko/974924e0692aa2171229dafa5f2561b2). Download the zip
      file and unzip inside src directory and rename to ardo_app.

    - Step 1: Create Job Skeletons
      For each job, create a job skeleton:
      bosh generate-job <job_name>
      In our example <job_name> is a web_ui  use command bosh generate-job web_ui.

        - Create control scripts
          Every job needs a way to start and stop. You provide that by writing a control script and updating the monit file.
          The control script:
          Includes a start command and a stop command.
          Is an ERB template stored in the templates directory for the relevant job.

            - The control script for the web_ui job looks like this(vim jobs/web_ui/templates/ctl.erb):
               <pre><code>#!/bin/bash

              RUN_DIR=/var/vcap/sys/run/web_ui
              LOG_DIR=/var/vcap/sys/log/web_ui
              PIDFILE=${RUN_DIR}/pid

              case $1 in

              start)
              mkdir -p $RUN_DIR $LOG_DIR
              chown -R vcap:vcap $RUN_DIR $LOG_DIR

                    echo $$ > $PIDFILE
                
                    cd /var/vcap/packages/ardo_app
                
                    export PATH=/var/vcap/packages/ruby_1.9.3/bin:$PATH
                
                    exec /var/vcap/packages/ruby_1.9.3/bin/bundle exec \
                      rackup -p <%= p('port') %> \
                      >>  $LOG_DIR/web_ui.stdout.log \
                      2>> $LOG_DIR/web_ui.stderr.log
                
                    ;;

              stop)
              kill -9 `cat $PIDFILE`
              rm -f $PIDFILE

                    ;;

              *)
              echo "Usage: ctl {start|stop}" ;;

              esac
              </pre></code>
            - The monit file for the web_ui job looks like this(vim jobs/web_ui/monit):

                <pre><code>
                ---	
                name: web_ui
                templates:
                ctl.erb: bin/ctl
                packages:
                - ardo_app
                - ruby_1.9.3
                  properties:
                  port:
                  description: Port that web_ui app listens on
                  default: 80 </pre></code>
            - The templates block of the updated spec files for the example jobs look like this:(vim /jobs/web_ui/spec):
                <pre><code>  ---	
                name: web_ui
                templates:
                ctl.erb: bin/ctl
                packages:
                - ardo_app
                - ruby_1.9.3
                  properties:
                  port:
                  description: Port that web_ui app listens on
                  default: 80 </pre></code>

    - Step 3: Create Package Skeletons
        - Packages give BOSH the information needed to prepare the binaries and dependencies for your jobs.
          In our example, we run this command three times. Starting from the bottom of the dependency graph, we run it for libyaml_0.1.4, ruby_1.9.3, and ardo_app.
          Create package skeletons starting from the bottom of your dependency graph.
          `bosh generate-package <dependency_name>`
          For our example run
          <pre><code>bosh generate-package libyaml_0.1.4
          bosh generate-package ruby_1.9.3
          bosh generate-package ardo_app</pre></code>

        - View the package skeletons with `tree`:
            <pre><code>packages
            ├── ardo_app
            │   ├── packaging
            │   ├── pre_packaging
            │   └── spec
            ├── libyaml_0.1.4
            │   ├── packaging
            │   ├── pre_packaging
            │   └── spec
            └── ruby_1.9.3
            ├── packaging
            ├── pre_packaging
            └── spec</pre></code>    

          > Notes    
          Use of the pre_packaging file is not recommended, and is not discussed in this tutorial.

        - Without using pre_packaging for our ardo_app we need to pack gems manually for further usage:
          <pre><code>cd src/ardo_app
          bundle package</code></pre>

        - Update the spec for each package. Refer to the example specs below for guidance.
            - Example libyaml package spec(`vim packages/libyaml_0.1.4/spec`)
                <pre>
                  <code>---
                  name: libyaml_0.1.4
                  
                  dependencies: []
                  
                  files:
                  - libyaml_0.1.4/yaml-0.1.4.tar.gz # From http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz</code>
                </pre>  
            - Example Ruby package spec(`vim packages/ruby_1.9.3/spec`)
                <pre>
                  <code>---
                  name: ruby_1.9.3

                  dependencies:
                  - libyaml_0.1.4

                  files:
                  - ruby_1.9.3/ruby-1.9.3-p484.tar.gz # http://cache.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p484.tar.gz
                  - ruby_1.9.3/rubygems-1.8.24.tgz    # http://production.cf.rubygems.org/rubygems/rubygems-1.8.24.tgz
                  - ruby_1.9.3/bundler-1.2.1.gem</code>
                </pre>  
            - Example ardo_app package spec(`vim packages/ardo_app/spec`)
                <pre>
                  <code>---
                  name: ardo_app
                  
                  dependencies:
                  - ruby_1.9.3
                  
                  files:
                  - ardo_app/**/*</code>
                </pre>

        - Update your packaging scripts. Refer to the example specs below for guidance.
            - Example libyaml packaging script(`vim packages/libyaml_0.1.4/packaging`)
                <pre>
                  <code>set -e -x
                  tar xzf libyaml_0.1.4/yaml-0.1.4.tar.gz
                  pushd yaml-0.1.4
                  ./configure --prefix=${BOSH_INSTALL_TARGET}
                  
                  make
                  make install
                  popd</code>
                </pre>  
            - Example Ruby packaging script(`vim packages/ruby_1.9.3/packaging`)
                <pre>
                  <code>
                  set -e -x
                  
                  tar xzf ruby_1.9.3/ruby-1.9.3-p484.tar.gz
                  pushd ruby-1.9.3-p484
                  ./configure \
                  --prefix=${BOSH_INSTALL_TARGET} \
                  --disable-install-doc \
                  --with-opt-dir=/var/vcap/packages/libyaml_0.1.4
                  
                  make
                  make install
                  popd
                  
                  tar zxvf ruby_1.9.3/rubygems-1.8.24.tgz
                  pushd rubygems-1.8.24
                  ${BOSH_INSTALL_TARGET}/bin/ruby setup.rb
                  popd
                  
                  ${BOSH_INSTALL_TARGET}/bin/gem install ruby_1.9.3/bundler-1.2.1.gem --no-ri --no-rdoc</code>
                </pre>  
            - Example ardo_app packaging script(`vim packages/ardo_app/packaging`)
                <pre>
                  <code>set -e -x
                  
                  cp -a ardo_app/* ${BOSH_INSTALL_TARGET}
                  
                  cd ${BOSH_INSTALL_TARGET}
                  
                  /var/vcap/packages/ruby_1.9.3/bin/bundle install \
                  --local \
                  --deployment \
                  --without development test</code>
                </pre>
    - Step 4: Add Blobs
        - When creating a release, you will likely use a source code repository. But releases often use tar files or other binaries, also known as blobs.
        - Download all the binary from the official location and make sure the file hash matches.
        - Here is a all files which you need to download
            - [yaml-0.1.4.tar.gz](http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz)
            - [ruby-1.9.3-p484.tar.gz](http://cache.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p484.tar.gz)
            - [rubygems-1.8.24.tgz](http://production.cf.rubygems.org/rubygems/rubygems-1.8.24.tgz)
            - [bundler-1.2.1.gem](https://rubygems.org/downloads/bundler-1.2.1.gem)
        - Inform BOSH where blobs are
            - Those files are blobs, and now you need the paths to the downloaded blobs on your local system.
                - Go through all your packages and make a list of local paths to the blobs you downloaded. Now you are ready to inform BOSH about these blobs.
                - If you downloaded the blob, its local path might be ~/Downloads. And For each blob, run:
                  <pre>
                  <code>bosh add-blob ~/Downloads/yaml-0.1.4.tar.gz libyaml_0.1.4/yaml-0.1.4.tar.gz
                  bosh add-blob ~/Downloads/ruby-1.9.3-p484.tar.gz ruby_1.9.3/ruby-1.9.3-p484.tar.gz
                  bosh add-blob ~/Downloads/rubygems-1.8.24.tgz ruby_1.9.3/rubygems-1.8.24.tgz
                  bosh add-blob ~/Downloads/bundler-1.2.1.gem ruby_1.9.3/bundler-1.2.1.gem</code>
                  </pre>


     



    
    
    
    


    



