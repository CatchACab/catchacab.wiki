## Links
- https://github.com/BVLC/caffe/wiki/Model-Zoo
- file:///C:/Intel/computer_vision_sdk_2018.4.420/deployment_tools/documentation/docs/_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html

## human_pose_estimation_demo
* C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\inference_engine\samples\create_msvc2017_solution.bat
* C:\Users\gustl\Documents\Intel\OpenVINO\inference_engine_samples_2017\Samples.sln
* build: release; human_pose_estimation_demo -> build
* C:\Intel\computer_vision_sdk_2018.4.420\bin\setupvars.bat
* C:\Users\gustl\Documents\Intel\OpenVINO\inference_engine_samples_2017\intel64\Release\human_pose_estimation_demo.exe -i cam -m C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\intel_models\human-pose-estimation-0001\FP32\human-pose-estimation-0001.xml

## object_detection_demo_ssd_async
important: <name>.bin, <name>.pb, <name>.mapping => <name>.xml
* generate xml (example: tensorflow; coffe is easier / also an option)
  * download and extract example
  * create labels file if not provided (see wiki here for example) & remove coded label check if labels don´t show
  * docs: file:///C:/Intel/computer_vision_sdk_2018.4.420/deployment_tools/documentation/docs/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_Object_Detection_API_Models.html
  * py C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\model_optimizer\mo_tf.py --input_model C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\frozen_inference_graph.pb --tensorflow_use_custom_operations_config C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\model_optimizer\extensions\front\tf\ssd_v2_support.json --tensorflow_object_detection_api_pipeline_config C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\pipeline.config --reverse_input_channels --output_dir C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\
* run it
  * C:\Intel\computer_vision_sdk_2018.4.420\bin\setupvars.bat
  * object_detection_demo_ssd_async.exe -i cam -m  C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\frozen_inference_graph.xml

## interactive_face_detection_demo
* ./interactive_face_detection_demo.exe -m C:/intel/computer_vision_sdk_2018.4.420/deployment_tools/intel_models/face-detection-retail-0004/FP32/face-detection-retail-0004.xml -m_ag C:/intel/computer_vision_sdk_2018.4.420/deployment_tools/intel_models/age-gender-recognition-retail-0013/FP32/age-gender-recognition-retail-0013.xml -m_em C:/intel/computer_vision_sdk_2018.4.420/deployment_tools/intel_models/emotions-recognition-retail-0003/FP32/emotions-recognition-retail-0003.xml -m_hp C:/intel/computer_vision_sdk_2018.4.420/deployment_tools/intel_models/head-pose-estimation-adas-0001/FP32/head-pose-estimation-adas-0001.xml -i cam

## CNN-HowManyFingers (https://github.com/jgv7/CNN-HowManyFingers)
* download zip + model_6cat.h5 (link in readme)
* extract and create folders data/NONE
* run (py/python3/python is fine): py application.py <Location where new images from wireframe generator are stored, i.e. C:\\Users\gustl\Documents\Intel\OpenVINO\inference_engine_samples_2017\intel64\Release\images\>