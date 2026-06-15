<div align="center">

# Яковлев Дмитрий

**Студент МГТУ им. Н.Э. Баумана · кафедра ИУ-1 · Системы управления летательными аппаратами**

Разрабатываю алгоритмы автономной навигации для мобильных роботов:  
локализация, SLAM, детекция препятствий, планирование маршрутов.

</div>

---

## Стек

**Языки**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white) ![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat&logo=mathworks&logoColor=white)

**Алгоритмы и направления**

![SLAM](https://img.shields.io/badge/SLAM-222222?style=flat) ![ICP](https://img.shields.io/badge/ICP-222222?style=flat) ![Kalman Filter](https://img.shields.io/badge/Kalman%20Filter-222222?style=flat) ![Path Planning](https://img.shields.io/badge/Path%20Planning-222222?style=flat) ![LiDAR](https://img.shields.io/badge/LiDAR-222222?style=flat)

**Библиотеки**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white) ![Pygame](https://img.shields.io/badge/Pygame-000000?style=flat&logo=python&logoColor=white)

**Железо**

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white) ![Hokuyo](https://img.shields.io/badge/Hokuyo%20UTM--30LX-555555?style=flat)

---

## Проекты

Все четыре проекта реализованы на одной физической платформе — мобильный колёсный робот (МКР) на базе Raspberry Pi 4 с лидаром Hokuyo UTM-30LX-EW.

| Репозиторий | Описание | Стек |
|---|---|---|
| [wheeled-robot-autopilot](https://github.com/SnupusS/wheeled-robot-autopilot) | Полный автопилот: ICP-локализация по карте, планировщик Hybrid A\*, управление рулевым приводом (DAC8532/SPI) и тяговым мотором (ШИМ) | Python, NumPy, SciPy, OpenCV, RPi.GPIO |
| [lidar-localization-icp](https://github.com/SnupusS/lidar-localization-icp) | ICP-локализация по карте CloudCompare. Два режима: реальное время с лидаром Hokuyo (SCIP 2.2 / TCP) и постфактум по записи | Python, SciPy (KD-tree), OpenCV |
| [lidar-dynamic-obstacles](https://github.com/SnupusS/lidar-dynamic-obstacles) | Детекция и трекинг движущихся объектов в 40 Гц: DBSCAN, фильтр Калмана, вычитание фона, подавление теней лидара | Python, NumPy, OpenCV |
| [lidar-slam-fastslam](https://github.com/SnupusS/lidar-slam-fastslam) | FastSLAM 2.0: одновременное построение карты и локализация. Симулятор лидара в цифровой модели квартиры на Pygame | Python, NumPy, SciPy, Matplotlib, Pygame |

---

## Публикация

> Пчелинцев В.Э., Косолапов И.Р., Ныркова Е.А., **Яковлев Д.П.** «Структура системы управления колёсного робота при движении в сложных окружающих условиях» // XLIX Академические чтения по космонавтике, 2025. Секция 17. С. 193–195.

---

## Контакты

[![Email](https://img.shields.io/badge/ydp04@mail.ru-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ydp04@mail.ru)
