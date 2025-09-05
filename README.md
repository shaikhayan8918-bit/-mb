# -mb
import React from "react";
import { View, Text, TouchableOpacity, TextInput, Image } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Ionicons } from "@expo/vector-icons";

export default function App() {
  return (
    <SafeAreaView className="flex-1 bg-white px-5">
      
      {/* Header */}
      <View className="flex-row items-center justify-between mt-4">
        <Text className="text-xl font-bold">Good morning, Ayan 👋</Text>
        <Ionicons name="person-circle-outline" size={36} color="black" />
      </View>

      {/* Main Action */}
      <View className="flex-1 justify-center items-center">
        <TouchableOpacity className="w-40 h-40 rounded-full bg-black justify-center items-center shadow-lg">
          <Ionicons name="mic-outline" size={64} color="white" />
          <Text className="text-white mt-2 text-lg">Tap to Speak</Text>
        </TouchableOpacity>

        <TouchableOpacity className="mt-6 flex-row items-center space-x-2">
          <Ionicons name="camera-outline" size={28} color="black" />
          <Text className="text-lg font-medium">Or Snap Your Meal</Text>
        </TouchableOpacity>
      </View>

      {/* Daily Log Preview */}
      <View className="bg-gray-100 rounded-2xl p-4 mb-6">
        <Text className="text-base font-semibold mb-2">Today’s Log</Text>
        <View className="flex-row justify-between">
          <Text className="text-sm text-gray-700">Workout: Pushups (3x10)</Text>
          <Text className="text-sm font-medium text-green-600">✔ Saved</Text>
        </View>
        <View className="flex-row justify-between mt-1">
          <Text className="text-sm text-gray-700">Meal: Chicken & Rice</Text>
          <Text className="text-sm font-medium text-green-600">✔ Saved</Text>
        </View>
      </View>

      {/* Streak & Motivation */}
      <View className="flex-row justify-between items-center mb-6">
        <Text className="text-sm text-gray-600">🔥 7-Day Streak</Text>
        <Text className="text-sm text-blue-600">“Consistency wins.”</Text>
      </View>
    </SafeAreaView>
  );
}
