# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 (stable-diffusion-v1-5/stable-diffusion-v1-5), thư viện Hugging Face Diffusers, Google Colab GPU T4.
- Prompt (ghi các prompt đã dùng): 
    - G1: Dashcam photo, schoolchild stepping out from behind a parked city bus, partially occluded by the bus, Vietnamese residential street, daytime.
    - G2: Dashcam photo, pedestrian holding umbrella crossing Hanoi street, heavy rain at night, wet asphalt, headlights.
    - G3: Dashcam photo, three pedestrians walking in narrow Vietnamese alley, parked motorcycles and cars, daylight.
    - G4: Dashcam photo, pedestrian walking on the roadside, dense morning fog, city bus and cars ahead, Vietnamese urban road.
    - G5: Dashcam photo, pedestrians crossing between slow-moving motorcycles and cars at a crowded Hanoi intersection, city bus ahead, evening rush hour.
    - Negative prompt: Cartoon, illustration, CGI, aerial view, portrait, empty street, deformed human, extra limbs, fused bodies, distorted vehicle, blurry, watermark.
- Số ảnh sinh ra: 40           Số ảnh giữ lại: 21
- Lỗi thường gặp ở ảnh AI: 
    - Thiếu đối tượng quan trọng, chẳng hạn trẻ em hoặc xe buýt đang đỗ.
    - Vị trí và hành động của đối tượng không đúng mô tả trong prompt.
    - Khả năng tái hiện các tình huống giao thông phức tạp còn hạn chế.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
    - Ưu điểm: Linh hoạt trong việc tạo bối cảnh đường phố Việt Nam, đa dạng cảnh quan, phương tiện, thời tiết và điều kiện ánh sáng mà không cần xây dựng môi trường mô phỏng 3D.
    - Hạn chế: Khó kiểm soát chính xác vị trí, số lượng và hành động của đối tượng; có thể sinh ảnh sai kịch bản hoặc biến dạng. Không tự động cung cấp ground truth về bounding box, segmentation mask hay độ sâu như môi trường mô phỏng CARLA có thể cung cấp. Cần QC thủ công.
