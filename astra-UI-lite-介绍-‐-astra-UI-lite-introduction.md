# 简体中文 
***or [English](#English)***

## 简介
### 基本信息
`astra UI lite` 是一个基于**纯 C 语言**的**轻量化**多级菜单 UI 框架。

`astra UI lite` 由以下几个部分组成，其中包括：
+ 用户层元素（**用户需要了解的部分**）
	+ `astra_info_bar` ：从屏幕上方弹出一小段距离的信息栏，用户可以通过 `astra_push_info_bar` 方法来生成并显示一个信息栏，用于作为消息提醒。
	+ `astra_pop_up` ：从屏幕上方弹出到屏幕中间的消息弹窗。与信息栏类似，只不过样式有所不同。用户可以通过 `astra_push_pop_up` 方法生成并显示一个消息弹窗。
	+ `astra_list_item` ：多级菜单列表项。包含如下类别：
		+ `list_item` ：单纯以文字形式呈现的列表项，多用于进入下一级页面。
		+ `switch_item` ：开关列表项，可以用作控制某个 `bool` 类型的变量。
		+ `button_item` ：按钮列表项，可以用作某种事件的触发器。
		+ `slider_item` ：滑块列表项，可以用于控制某个变量在范围内改变数值。
		+ `user_item` ：用户列表项，用户可以自行编写其对应的功能函数并作为创建该项时的参数，`astra UI Lite` 会负责在用户进入该 `item` 时调用对应的功能函数。
+ 系统级元素（**若您只是想部署并使用 `astra ui lite` ，无需了解此部分**）
	+ `astra_selector` ：选择器。呈现形式为在列表中高亮的矩形，给用户提供视觉指导。除此之外还负责页面 (包括用户 `user_item` ) 之间的相互跳转。
	+ `astra_camera` ：相机。控制用户的可视区域。直观来说就是控制所有元素基于什么坐标原点进行渲染，以此来实现视角的变换和平移。

## 硬件要求
### 处理器/开发板
`astra UI Lite` 可以支持目前主流的硬件平台，包括 `STM32` 、`Arduino` 、`ESP32` 等。
`astra UI Lite` 基于纯 C 语言完成。理论上讲您无需额外操作即可让上述硬件平台原生支持 `astra UI Lite` 。
但仍有一些**推荐的**硬件平台配置，若您的硬件平台满足以下配置，可能会获得比较优秀的使用体验：
> 注意：下列要求仅为**推荐要求**，笔者当然也期待更多优秀的同好将 `astra UI Lite` 部署到更低性能、更少资源的平台上。

+ 主频率*大于等于 30 MHz*
+ 显示数据传输总线速率（如 `SPI` ）*大于 1 Mbps*
	+ 若您的传输速率达不到此要求，动画速度会变慢，但**不会影响使用**
+ RAM *大于等于 30 KB*
	+ 笔者的测试环境：
		+ `STM32` 平台
		+ 使用 `u8g2` 作为图形绘制库
		+ 使用 `u8g2` 内置字体
		+ 完整部署 `astra UI Lite`
		+ 创建了 15 个 `item` (实测创建 `item` 的数量对 FLASH 占用影响微乎其微)
+ 两个按键，分别用于 `选择上一项/返回上一级` 和 `选择下一项/确认`
	+ `astra UI Lite` 的运作不直接需要按键参与
	+ 您需要自行在自己的按键扫描处理函数中，使用如下函数对 `astra UI Lite` 进行控制：
		+ `astra_selector_go_prev_item()` ：选择上一个列表项。
		+ `astra_selector_go_next_item()` ：选择下一个列表项。
		+ `astra_selector_exit_current_item()` ：退出选择的列表项/取消。
		+ `astra_selector_jump_to_selected_item()` ：进入选择的列表项/确认。

> 在 `astra UI Lite` 测试阶段，笔者使用的硬件平台是 `STM32F103C8T6` 。
> 其具有 64 KB 的 RAM；72 MHz 的主频率。
> 如果您的硬件平台与笔者相同，可以直接刷入仓库中的源码，无需另外移植。
> 笔者的具体接线方式，可参考下文“例程”内容。

### 支持的屏幕
从理论上讲，`astra UI Lite` 不限制使用屏幕的分辨率、颜色和刷新率等。
但是，**推荐的**屏幕条件如下：
+ 硬件刷新率大于 50 帧每秒（`SSD1306` 的硬件刷新率是 106 帧每秒）
+ 屏幕高度（纵向）大于等于 32 像素
+ 屏幕宽度（横向）大于等于 64 像素

##  `astra UI Lite` 概述
完整的 `astra UI Lite` 分成**两个部分**，分别是：
+ `astra_ui_widget_core()` ：控件模块，负责绘制 `pop_up (弹窗)` 以及 `info_bar (信息栏)` 。
+ `astra_ui_main_core()` ：列表模块，负责绘制、组织和管理所有 `item` 。

笔者基于这样的逻辑，使得您可以在您的单片机启动后，首先显示和调用您自己的内容，同时执行 `astra_ui_widget_core()` 让 `astra UI Lite` 接管您的消息提示和弹窗。再通过后文会提到的 `ad_astra()` 接口，在**您需要的时候**进入 `astra UI Lite` 。
如果您只是想简单的在开机之后即显示 `astra UI Lite` 的内容，您只需要在您的主循环函数里**顺序执行**上述两个模块即可：
```c
void loop()
{
  astra_ui_widget_core();
  astra_ui_main_core();
}
```
`astra UI Lite` 包含了三个关键部分，分别是 `astra_ui_item` 、`astra_ui_drawer` 和 `astra_ui_core` 。分别起到了类型定义、渲染绘制和调度管理的作用。三者相互不干扰，代码间相互不耦合，同时按顺序包含。
下面，我们按照笔者编写 `astra ui Lite` 的顺序，一起来解构本项目，希望可以帮助您的理解。
###  `ad_astra()` 入口函数
`astra UI Lite` 框架中包含一个全局变量 `in_astra` ，它是 `astra UI Lite` 内核判断系统是否正处于 UI 中的标志位。
> 该标志位位于 `astra_ui_core.h` 中，对于该头文件，在后文会有详细的说明。

如果您需要手动控制是否进入 `astra UI Lite` ，您就需要使用此标志位和 `ad_astra()` 入口函数。
该函数的具体内容需要您自行修改，修改的注意事项和详细步骤请您参阅 *xxx*。
下面是笔者编写的一个函数范例。
```c
bool in_astra = false;  
  
/**  
 * @brief 进入astra ui lite  
 * * @note 需要运行在循环中  
 * @note 可以通过按键等传感器进行触发 当in_astra为true时进入astra ui lite  
 */
 void ad_astra()  
{  
  /**自行修改**/  
  if (in_astra) return;  
  static int64_t _key_press_span = 0;  
  static uint32_t _key_start_time = 0;  
  static bool _key_clicked = false;  
  static char _msg[100] = {};  
  
  if (HAL_GPIO_ReadPin(KEY1_GPIO_Port, KEY1_Pin) == GPIO_PIN_RESET || HAL_GPIO_ReadPin(KEY2_GPIO_Port, KEY2_Pin) == GPIO_PIN_RESET)  
  {  
    if (!_key_clicked)  
    {  
      _key_clicked = true;  
      _key_start_time = get_ticks();  
      //变量上限是0xFFFF 65535  
    }  
    if (get_ticks() - _key_start_time > 1000 && _key_clicked)  
    {  
      _key_press_span = get_ticks() - _key_start_time;  
      if (_key_press_span <= 2500)  
      {  
        sprintf(_msg, "继续长按%.2f秒进入.", (2500 - _key_press_span) / 1000.0f);  
        astra_push_info_bar(_msg, 2000);  
      } else if (_key_press_span > 2500)  
      {  
        astra_push_info_bar("玩得开心! :p", 2000);  
        in_astra = true;  
        astra_init_list();  
        _key_clicked = false;  
        _key_start_time = 0;  
        _key_press_span = 0;  
      }  
    }  
  } else  
  {  
    _key_clicked = false;  
    if (_key_press_span != 0)  
    {  
      astra_push_info_bar("bye!", 2000);  
      _key_press_span = 0;  
    }  
  }  
  /**自行修改**/  
}
```
在上述范例中，笔者编写了一个简易的双按键扫描状态机。在按键长按超过 1秒时，通过 `astra_push_info_bar()` 弹出信息栏对用户进行提示。长按 2.5 秒后，进入 `astra UI Lite` 并弹出另外的信息栏。
> 这里也是一个很好的例子，可以解释笔者为什么将 `astra UI Lite` 分为了两个模块。在任何情况下，您都可以通过单独调用 `astra_ui_widget_core()` 的方式，来使用 `astra UI Lite` 接管您的消息弹窗。

本质上，该函数起到了在合适的时候将变量 `in_astra` 置 1 的作用，使得 `astra_ui_main_core()` 可以在合适的时候执行。您无需担心何时需要将变量 `in_astra` 清零，在 `astra_ui_main_core()` 中，笔者已经将退出 `astra_ui_main_core()` 的逻辑进行了编写。
> 在 `astra_ui_core.h` 文件中，包含了宏定义 `ALLOW_EXIT_ASTRA_UI_BY_USER` 。该宏值为 1 时，当用户位于 `astra UI Lite` 首页面时，如果触发按键退出操作，则会将变量 `in_astra` 清零，从而退出 UI 。该宏值为 0 时，反之。您可以通过修改该宏值，来实现您自己的需求。

###  `astra_ui_draw_driver` 屏幕绘制驱动库
在使用 `C++` 实现的 `astra UI` 中，为了方便移植部署，笔者使用 `HAL` 来完成了 UI 与系统硬件的衔接。在优雅简洁的同时，也带来了额外的内存开销和学习门槛。在 `astra UI Lite` 中，为了保留易于移植的核心特性，笔者使用宏定义的方式，实现了类似 `HAL` 的思想。
`astra_ui_draw_driver` 包含 `astra_ui_draw_driver.h` 和 `astra_ui_draw_driver.c` 。二者都是移植部署过程中至关重要的文件。
其中 `.h` 文件包含了所有 `astra UI Lite` 使用到的绘制函数宏定义。`.c` 文件包含了 oled 屏幕初始化所需函数等，需要用户自行修改。
> 笔者在这里不涉及移植部署过程的细节，只做一些基本的讲解，在后文的移植部署教程中，会对此部分有更详细的介绍。同时也会指导您一步步修改代码，并完成移植部署。

下面是笔者使用 `STM32` + `u8g2` 图形库时，编写的 `astra_ui_draw_driver.h` 的部分内容截取。
```c
#define OLED_HEIGHT 64  
#define OLED_WIDTH 128  
  
#define get_ticks() launcher_get_tick_ms()  
#define delay(ms) HAL_Delay(ms)  
#define oled_set_font(font) u8g2_SetFont(&u8g2, font)  
#define oled_draw_str(x, y, str) u8g2_DrawStr(&u8g2, x, y, str)  
#define oled_draw_UTF8(x, y, str) u8g2_DrawUTF8(&u8g2, x, y, str)  
#define oled_get_str_width(str) u8g2_GetStrWidth(&u8g2, str)  
#define oled_get_UTF8_width(str) u8g2_GetUTF8Width(&u8g2, str)  
#define oled_get_str_height() u8g2_GetMaxCharHeight(&u8g2)  
#define oled_draw_pixel(x, y) u8g2_DrawPixel(&u8g2, x, y)  
#define oled_draw_circle(x, y, r) u8g2_DrawCircle(&u8g2, x, y, r, U8G2_DRAW_ALL)  
#define oled_draw_R_box(x, y, w, h, r) u8g2_DrawRBox(&u8g2, x, y, w, h, r)  
#define oled_draw_box(x, y, w, h) u8g2_DrawBox(&u8g2, x, y, w, h)  
#define oled_draw_frame(x, y, w, h) u8g2_DrawFrame(&u8g2, x, y, w, h)  
#define oled_draw_R_frame(x, y, w, h, r) u8g2_DrawRFrame(&u8g2, x, y, w, h, r)  
#define oled_draw_H_line(x, y, l) u8g2_DrawHLine(&u8g2, x, y, l)  
#define oled_draw_V_line(x, y, h) u8g2_DrawVLine(&u8g2, x, y, h)  
#define oled_draw_line(x1, y1, x2, y2) u8g2_DrawLine(&u8g2, x1, y1, x2, y2)  
#define oled_draw_H_dotted_line(x, y, l) u8g2_DrawHDottedLine(&u8g2, x, y, l)  
#define oled_draw_V_dotted_line(x, y, h) u8g2_DrawVDottedLine(&u8g2, x, y, h)  
#define oled_draw_bMP(x, y, w, h, bitMap) u8g2_DrawBMP(&u8g2, x, y, w, h, bitMap)  
#define oled_set_draw_color(color) u8g2_SetDrawColor(&u8g2, color)  
#define oled_set_font_mode(mode) u8g2_SetFontMode(&u8g2, mode)  
#define oled_set_font_direction(dir) u8g2_SetFontDirection(&u8g2, dir)  
#define oled_draw_pixel(x, y) u8g2_DrawPixel(&u8g2, x, y)  
#define oled_clear_buffer() u8g2_ClearBuffer(&u8g2)  
#define oled_send_buffer() u8g2_SendBuffer(&u8g2)  
#define oled_send_area_buffer(x, y, w, h) u8g2_UpdateDisplayArea(&u8g2, x, y, w, h)
```
篇幅所限，其他内容不再展开赘述，本部分内容对于您理解 `astra UI Lite` 背后的运行逻辑并不起到至关重要的作用。
###  `astra_ui_item` 元素行为库
下面进入到更核心的部分。
`astra UI Lite` 的一切成员，都以 `item` 的形式被组织和管理。
`astra_ui_item` 元素行为库由 `astra_ui_item.h` 和 `astra_ui_item.c` 组成。
在 `astra_ui_item.h` 文件中，笔者编写了信息栏、消息弹窗、列表项（其中，`switch_item` 、`button_item` 、`slider_item` 和 `user_item` 等特殊列表项作为普通列表项 `list_item` 的派生类被组织和管理）、选择器和摄像机的结构体定义，以及其需要的各种初始化和功能函数。
下面就对每个部分进行分别讲解。
####  `astra_info_bar` 信息栏
```c
#define INFO_BAR_HEIGHT 15  
#define INFO_BAR_OFFSET 10  
  
typedef struct astra_info_bar_t  
{  
  char *content;  
  uint16_t span;  
  float y_info_bar, y_info_bar_trg, w_info_bar, w_info_bar_trg;  
  bool is_running;  
  uint32_t time_start;  
  uint32_t time;  
} astra_info_bar_t;  
  
extern astra_info_bar_t astra_info_bar;  
  
extern void astra_push_info_bar(char *_content, const uint16_t _span);
```
上述代码即为 `astra_info_bar` 的类型定义。在结构体内，存储了信息栏的文字信息、持续时间和一些内部参数。
`astra_info_bar` 隶属于 `astra_ui_widget_core` ，用户可以通过调用 `astra_push_info_bar(char *_content, const uint16_t _span)` 的方式弹出对应的信息栏。
####  `astra_pop_up` 消息弹窗
```c
#define POP_UP_HEIGHT 20  
#define POP_UP_OFFSET 8  
  
typedef struct astra_pop_up_t  
{  
  char *content;  
  uint16_t span;  
  float y_pop_up, y_pop_up_trg, w_pop_up, w_pop_up_trg;  
  bool is_running;  
  uint32_t time_start;  
  uint32_t time;  
} astra_pop_up_t;  
  
extern astra_pop_up_t astra_pop_up;  
  
extern void astra_push_pop_up(char *_content, const uint16_t _span);
```
消息弹窗的类型定义和使用方法基本与信息栏相同，笔者在此便不再赘述。
####  `astra_list_item` 列表项
列表项有如下类型，由枚举进行管理和区分。
```c
typedef enum  
{  
  list_item,  
  switch_item,  
  slider_item,  
  user_item,  
} astra_list_item_type_t;
```
该枚举类型是 `item` 类型的标志，下文中的 `selector 选择器` 会通过 `item` 中存储的该枚举类型的值来正确渲染 `item` 。
#####  `list_item` 普通列表项
```c
typedef struct astra_list_item_t  
{  
  astra_list_item_type_t type;  
  char *content;  
  
  uint8_t layer;  
  float y_list_item, y_list_item_trg;  
  uint8_t child_num;  
  struct astra_list_item_t *child_list_item[MAX_LIST_CHILD_NUM];  
  struct astra_list_item_t *parent;  
} astra_list_item_t;
```
最基础的列表项，承担了页面跳转的作用。