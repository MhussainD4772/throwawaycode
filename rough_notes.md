package com.ptaf.utils;

import com.microsoft.playwright.*;
import java.nio.file.Paths;
import java.util.List;

public class OutlookLoginCheck {
    public static void main(String[] args) {
        String log = Paths.get(
                System.getProperty("user.home"),
                "qa1-netlog.json").toString();

        try (Playwright pw = Playwright.create();
             Browser b = pw.chromium().launch(
                 new BrowserType.LaunchOptions()
                     .setHeadless(false)
                     .setArgs(List.of(
                         "--log-net-log=" + log)))) {

            Page p = b.newPage();
            try {
                p.navigate("https://vsargwebqa01.myfnb.us:5048/");
                System.out.println("Opened: " + p.title());
            } catch (PlaywrightException e) {
                System.out.println("Failed: "
                        + e.getMessage().split("\n")[0]);
            }
        }
        System.out.println("Log: " + log);
    }
}
