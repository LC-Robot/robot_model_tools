# 运行 convert_urdf.py 的方法

本项目中的URDF模型可以通过提供的脚本转换为USD格式，以便在NVIDIA Isaac Sim等环境中使用。

### 步骤

1.  **激活Conda环境**

    首先，请确保您已经激活了包含Isaac Sim及其依赖的Conda环境。

    ```bash
    conda activate env_isaaclab
    ```

2.  **执行转换脚本**

    运行 `convert_urdf.py` 脚本，并提供两个参数：
    *   **参数1**: 输入的URDF文件路径。
    *   **参数2**: 输出的USD文件路径。

    ```bash
    python convert_urdf.py go2_z1_description/urdf/go2_z1.urdf urdf2usd/converted_usd/go2_z1.usd
    ```

    执行成功后，转换好的USD文件将会保存在指定的输出路径下。