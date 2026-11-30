package com.ptaf.utils;

import com.microsoft.playwright.*;
import java.nio.file.Paths;

public class OutlookLoginCheck {
    public static void main(String[] args) {
        try (Playwright playwright = Playwright.create()) {

            BrowserContext edge = playwright.chromium()
                    .launchPersistentContext(
                        Paths.get(System.getProperty("user.home"),
                                "playwright-outlook-profile"),
                        new BrowserType.LaunchPersistentContextOptions()
                                .setChannel("msedge")
                                .setHeadless(false));

            Page page = edge.pages().get(0);
            page.navigate("https://vsargwebqa01.myfnb.us:5048/");
            System.out.println("Opened: " + page.title());

            page.waitForTimeout(15000);
            edge.close();
        }
    }
}
