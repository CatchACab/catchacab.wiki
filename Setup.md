links:
- https://github.com/BVLC/caffe/wiki/Model-Zoo

human_pose_estimation_demo
1. C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\inference_engine\samples\create_msvc2017_solution.bat
2. C:\Users\gustl\Documents\Intel\OpenVINO\inference_engine_samples_2017\Samples.sln
3. build: release; human_pose_estimation_demo -> build
3. C:\Users\gustl\Documents\Intel\OpenVINO\inference_engine_samples_2017\intel64\Release\human_pose_estimation_demo.exe -i cam -m C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\intel_models\human-pose-estimation-0001\FP32\human-pose-estimation-0001.xml


object_detection_demo_ssd_async:
1. generate xml (example: tensorflow; coffe is easier / also an option)

important: <name>.bin, <name>.pb, <name>.mapping

1.1 download and extract example
1.2 create labels file if not provided (see wiki here for example) & remove coded label check if labels don´t show
1.end py C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\model_optimizer\mo_tf.py --input_model C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\frozen_inference_graph.pb --tensorflow_use_custom_operations_config C:\Intel\computer_vision_sdk_2018.4.420\deployment_tools\model_optimizer\extensions\front\tf\ssd_v2_support.json --tensorflow_object_detection_api_pipeline_config C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\pipeline.config --reverse_input_channels --output_dir C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\
2. run it
2.1 object_detection_demo_ssd_async.exe -i cam -m  C:\Users\gustl\Downloads\ssd_mobilenet_v2_coco_2018_03_29.tar\ssd_mobilenet_v2_coco_2018_03_29\ssd_mobilenet_v2_coco_2018_03_29\frozen_inference_graph.xml