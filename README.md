# Smart-Traffic-Light-MATLAB
MATLAB simulation of an adaptive traffic light control system

clc;
clear;

% Simulated traffic density (number of vehicles)
traffic_density = randi([5 50], 1, 4);

% Adaptive signal timing
signal_time = traffic_density * 0.5;

signals = {'North', 'East', 'South', 'West'};

figure;
bar(signal_time);
title('Smart Traffic Signal Timing based on Traffic Density');
xlabel('Traffic Direction');
ylabel('Green Signal Time (seconds)');
set(gca, 'XTickLabel', signals);
grid on;

disp('Traffic Density (Vehicles):');
disp(array2table(traffic_density, 'VariableNames', signals));

disp('Signal Timing (Seconds):');
disp(array2table(signal_time, 'VariableNames', signals));
